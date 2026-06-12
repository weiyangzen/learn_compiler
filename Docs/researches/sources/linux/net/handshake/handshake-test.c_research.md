# Research: sources/linux/net/handshake/handshake-test.c

## Purpose
Provides KUnit coverage for the handshake request allocation, submission, lookup, cancellation, completion-race behavior, and destroy callback paths.

## Important APIs/Data Structures
- Test `handshake_proto` fixtures cover invalid classes, missing callbacks, excessive private size, and valid protocol definitions.
- Parameterized allocation cases use `KUNIT_ARRAY_PARAM`.
- Test cases exercise `handshake_req_alloc()`, `handshake_req_submit()`, `handshake_req_hash_lookup()`, `handshake_req_next()`, `handshake_complete()`, and `handshake_req_cancel()`.
- `handshake_api_suite` registers the suite through `kunit_test_suites()`.

## Control Flow
Allocation tests run table-driven cases and assert NULL/non-NULL results. Submit tests create TCP sockets, sometimes attach files with `sock_alloc_file()`, then assert error paths for NULL req, NULL sock, NULL `sock->file`, max pending, and duplicate submission. Cancellation tests cover before accept, after accept, and after completion. Destroy testing installs an `hp_destroy` callback, cancels, forces `__fput_sync()`, and checks the callback saw the request.

## Dependencies
- KUnit and `EXPORTED_FOR_KUNIT_TESTING` namespace imports.
- Socket creation and file APIs.
- Internal handshake APIs exposed with `EXPORT_SYMBOL_IF_KUNIT`.

## Integration Points
- Built by `sources/linux/net/handshake/Makefile` when `CONFIG_NET_HANDSHAKE_KUNIT_TEST` is enabled.
- Validates the request lifecycle implemented in `request.c` and per-net access from `netlink.c`.

## Risks
- Tests manipulate `hn->hn_pending` directly and must restore it to avoid affecting subsequent tests.
- Socket/file lifetime ordering is central; tests use `fput()` and `__fput_sync()` where needed.
- Coverage does not exercise real generic-netlink user-agent accept/done message encoding.

## Test/Build Signals
- KUnit suite name is `Handshake API tests`.
- Build requires `CONFIG_KUNIT` and `CONFIG_NET_HANDSHAKE_KUNIT_TEST`.
