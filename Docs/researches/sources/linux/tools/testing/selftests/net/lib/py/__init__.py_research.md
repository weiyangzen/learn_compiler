# Research: sources/linux/tools/testing/selftests/net/lib/py/__init__.py

## Purpose
This file defines the public Python helper package for networking selftests. It re-exports constants, kselftest assertions/runners, namespace helpers, command wrappers, BPF helpers, netdevsim helpers, and YNL family wrappers from sibling modules.

## Important APIs/Data Structures
- `__all__` lists the supported public symbols.
- Re-exported kselftest APIs include `ksft_run`, `ksft_exit`, assertions, variants, and result helpers.
- Re-exported environment helpers include `NetNS`, `NetNSEnter`, `cmd`, `bkg`, `defer`, `ip`, `bpftool`, `wait_port_listen`, and `wait_file`.
- Re-exported netlink helpers include `YnlFamily`, `EthtoolFamily`, `RtnlFamily`, `NetdevFamily`, `DevlinkFamily`, and related classes.

## Control Flow
Importing `lib.py` imports all sibling helper modules and exposes their names. There is no runtime logic beyond imports and `__all__`.

## Dependencies
The package depends on all imported sibling modules and, through `ynl.py`, on either installed or in-tree YNL libraries and specs.

## Integration Points
Python net selftests use `from lib.py import ...` to avoid knowing the internal module layout. The listed `link_netns.py` imports its runner, assertions, command wrapper, namespace helpers, and `RtnlFamily` from here.

## Risks
Because imports are eager, a missing YNL dependency can cause package import to skip via `ynl.py` even for tests that may not directly use YNL. Public API stability depends on `__all__` matching the re-exported names.

## Test/Build Signals
There is no build step. Import success and successful execution of Python selftests that use the package are the relevant signals.
