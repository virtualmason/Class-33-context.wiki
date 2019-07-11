Welcome to the Class-33-context wiki!

React context is actually very simple. It allows you to avoid prop drilling by wrapping your parent container component that gives all the children access without having to pass props from component to component. You first bring the library in with : const ThemeContext = React.createContext('light');.

Then wrap parent component with:
<ThemeContext.Provider value="dark">
        <Toolbar />
      </ThemeContext.Provider>

On the page you want to use the prop use:

import React, { useContext } from 'react';

// ...

function Display() {
  const value = useContext(ThemeContext);
  return <div>The answer is {value}.</div>;
}
