A place to drop ideas about potential teenytest plugins

* teenytest-benchmark - An `analyzers`-time wrapper that measures the time of each userFunction/test/suite
* teenytest-ignore - Allow users to skip tests and suites by indicating to ignore in the name
* teenytest-focus - Allow users to skip all but one (or several) tests and suites by indicating it in the name
* teenytest-promise - A `translators`-time wrapper that allows userFunctions to return a promise, the plugin would then wait for the promise to resolve/reject before calling back to indicate it was done
* teenytest-instrument - A `transformers`-time (note: source transformers aren't currently implemented) plugin that would allow users to configure source code instrumentation like istanbul before anything runs