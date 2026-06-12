# Research: sources/gcc/libitm/method-serial.cc

## Purpose
Provides the serial-family backends: plain serial with undo logging, serial-irrevocable direct execution, serial-irrevocable-on-write, and HTM-backed serial fallback dispatch.

## Important APIs/Data Structures
Defines `serial_mg`, `serialirr_dispatch`, `serial_dispatch`, `serialirr_onwrite_dispatch`, `htm_mg`, and `htm_dispatch`. Also exports `dispatch_serial*`, `dispatch_htm`, `gtm_thread::serialirr_mode`, and `_ITM_changeTransactionMode`.

## Control Flow
`serialirr_dispatch` executes memory operations directly and cannot roll back. `serial_dispatch` logs writes before direct stores. `serialirr_onwrite_dispatch` upgrades into irrevocable serial mode on first write. `serialirr_mode` upgrades the serial lock, commits any backend-specific state, and swaps the active dispatch to irrevocable mode.

## Dependencies
Depends on `libitm_i.h`, serial lock semantics in `gtm_thread`, and optional HTM fastpath support.

## Integration Points
These backends are the compatibility and fallback layer used by retry logic, uninstrumented code paths, nested transactions requiring closed nesting, and explicit `_ITM_changeTransactionMode`.

## Risks
Safety relies on correct serial-lock upgrade behavior and on never attempting rollback once irrevocable. The file also carries the HTM enable/disable toggle, so bugs here can affect both software and hardware paths.

## Test/Build Signals
`reentrant.c` and `cancel.c` are strong behavioral signals. `notx.c` and `simple-*` also validate the baseline serial/fallback experience.
