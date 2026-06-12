# Research: sources/llvm-project/lldb/test/API/symstore/TestSymStore.py

## Purpose
- Contains LLDB test case code for `TestSymStore`, organized around `MockedSymStore`, `NtSymbolPath`, `HTTPServer`, `HTTPSServer`, `SelfSignedCert`, `RedirectHandler`, `RequestCounter`, `SymStoreTests`.

## Important APIs/Data Structures
- `MockedSymStore` derives from no explicit base; helper/setup methods include `__init__`, `get_key_pdb`, `__enter__`, `__exit__`.
- `NtSymbolPath` derives from no explicit base; helper/setup methods include `__init__`, `__enter__`, `__exit__`.
- `HTTPServer` derives from no explicit base; helper/setup methods include `__init__`, `__enter__`, `__exit__`.
- `HTTPSServer` derives from no explicit base; helper/setup methods include `__init__`, `__enter__`, `__exit__`.
- `SelfSignedCert` derives from no explicit base; helper/setup methods include `__init__`.
- `RedirectHandler` derives from `http.server.BaseHTTPRequestHandler`; helper/setup methods include `do_GET`, `log_message`.
- `RequestCounter` derives from `http.server.SimpleHTTPRequestHandler`; helper/setup methods include `__init__`, `do_GET`.
- `SymStoreTests` derives from `TestBase` and defines test entry points `test_no_symstore_url`, `test_external_lookup_off`, `test_local_dir`, `test_http_not_found`, `test_http`, `test_sympath_local_dir`, `test_sympath_local_srv`, `test_sympath_srv` among others; helper/setup methods include `build_inferior`, `assertFiles`, `try_breakpoint`.
- Important API calls and harness hooks seen in the file include `lldb.SBModuleSpec`, `spec.SetFileSpec`, `lldb.SBModule`, `module.GetUUIDString().replace('-', '').upper`, `self._test.runCmd`, `self.build`, `self.runCmd`, `self.dbg.CreateTarget`, `target.BreakpointCreateByName`, `self.build_inferior`, `lldb.SBFileSpec`, `bp.GetNumLocations`, `module.GetUUIDString().replace`, `self.dbg.SetErrorFileHandle`.
- Decorators constrain execution or expected outcomes: `skipUnlessPackageAvailable('cryptography')`.

## Control Flow
- The LLDB test runner instantiates the `TestBase`/DAP-derived class, applies skip/xfail decorators, runs any `setUp` helper, builds the local fixture, then executes each `test_*` method as an independent scenario.
- Some checks route through LLDB command interpreter text commands, so command success and emitted output are part of the control path.

## Dependencies
- Imports: `datetime`, `http.server`, `ipaddress`, `os`, `shutil`, `socketserver`, `ssl`, `sys`, `threading`, `from functools`, `lldb`, `from lldbsuite.test.decorators`.
- Normally built by the LLDB test suite from fixtures in `sources/llvm-project/lldb/test/API/symstore` and shared `Makefile.rules` infrastructure where present.

## Integration Points
- Integrates with LLDB public Python APIs (`SBDebugger`, `SBTarget`, `SBProcess`, `SBThread`, `SBFrame`, `SBValue`, `SBBreakpoint`, `SBWatchpoint`, or related handles as used by the calls above).

## Risks
- Platform decorators indicate known portability boundaries; removing or changing them can expose unsupported OS, architecture, debug-info, or runtime behavior.
- Timing, process scheduling, pseudo-terminal, or timeout behavior can make this test sensitive under slow or remote builders.

## Test and Build Signals
- Test runner signal is the listed `test_*` methods: `test_no_symstore_url`, `test_external_lookup_off`, `test_local_dir`, `test_http_not_found`, `test_http`, `test_sympath_local_dir`, `test_sympath_local_srv`, `test_sympath_srv`, `test_sympath_cache_explicit`, `test_sympath_cache_implicit`, `test_sympath_cache_invalid`, `test_sympath_cache_empty`, ....
- Build signal is a successful LLDB API test-suite build of the local fixture before launch/attach.
- Assertions look for scenario-specific strings or state such as `Check that breakpoint doesn't resolve without SymStore.`, `Check that breakpoint doesn't resolve with external lookup disabled.`, `Check that breakpoint resolves with local SymStore.`, `Check that we don't issue a warning for a 404 response from a symbol server.`, `Check that breakpoint resolves with remote SymStore.`, `Check that breakpoint resolves with remote SymStore via HTTPS.`.
