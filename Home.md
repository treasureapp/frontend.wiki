`npm run setup`
`npm start -s`

Possible Errors: 
- `(FSEvents.framework) FSEventStreamStart: register_with_server: ERROR: f2d_register_rpc() => (null) (-22)` [fix increase file watch limit; install watchman](https://github.com/facebook/react-native/issues/9309#issuecomment-238966924)
  - libtool missing [fix](https://github.com/facebook/watchman/issues/486#issuecomment-308589426)
  - `./autogen.sh: line 16: aclocal: command not found` [fix install (`brew install autotools`)](http://blog.kukiel.net/2010/01/automake-aclocal-command-not-found.html)