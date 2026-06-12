# Research: sources/linux/tools/testing/selftests/net/lib/py/ynl.py

## Purpose
`ynl.py` locates and imports the kernel YNL Python library for networking selftests, then provides convenience family wrappers for common netlink specs.

## Important APIs/Data Structures
- `SPEC_PATH` points to installed `net/lib/specs` or in-tree `Documentation/netlink/specs`.
- Re-exported YNL classes include `YnlFamily`, `NlError`, `NlPolicy`, and `Netlink`.
- Wrapper classes include `EthtoolFamily`, `RtnlFamily`, `RtnlAddrFamily`, `NetdevFamily`, `NetshaperFamily`, `NlctrlFamily`, `DevlinkFamily`, and `PSPFamily`.

## Control Flow
On import, the module checks for `kselftest-list.txt` to distinguish installed selftests from in-tree execution, appends the correct tools path to `sys.path`, imports the appropriate YNL package, or emits a KTAP skip and exits with code 4 if import fails. Wrapper constructors load fixed YAML specs with schema validation disabled.

## Dependencies
It depends on `lib.py.consts`, `ksft_pr`, `ktap_result`, kernel YNL Python modules, and netlink YAML spec files.

## Integration Points
The wrappers are re-exported by `lib/py/__init__.py`. `link_netns.py` uses `RtnlFamily` for rtnetlink notification subscription and checking.

## Risks
Import-time skip exits the process, so any test importing `lib.py` can be affected by missing YNL even if it only indirectly needs it. Spec names and relative layout must match kernel source/install conventions.

## Test/Build Signals
Import success and ability to instantiate family wrappers are the core signals. Missing YNL produces a TAP skip line and exit code 4.
