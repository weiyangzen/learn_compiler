# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_fuchsia.cpp

## Purpose
`sanitizer_fuchsia.cpp` implements Fuchsia-specific sanitizer common runtime hooks. It adapts process, thread, timing, memory mapping, logging, environment, and startup behavior to Zircon primitives.

## Important APIs/Data Structures
Important globals are `ShadowBounds`, `gSanitizerHeapVmar`, `StoredArgv`, `StoredEnviron`, `MainThreadStackBase`, and `MainThreadStackSize`. Key APIs include `internal__exit`, timing helpers, `internal_getpid`, `GetThreadStackTopAndBottom`, futex wrappers, `MmapOrDie`, `ReservedAddressRange` methods, `UnmapOrDie`, `RawWrite`, `GetEnv`, `ReadBinaryName`, `GetRandom`, and `__sanitizer_startup_hook`.

## Control Flow
Startup enters through `__sanitizer_startup_hook`, stores argv/env/stack data, and calls `EarlySanitizerInit`. Memory allocation creates VMOs, maps them into a sanitizer heap VMAR when possible, falls back to the root VMAR, records mmap totals, and closes handles. Logging batches complete lines into `__sanitizer_log_write`. Several unsupported common hooks call `UNIMPLEMENTED` or return minimal behavior.

## Dependencies
The file is guarded by `SANITIZER_FUCHSIA` and includes Zircon headers, pthread/stdlib/unistd, `sanitizer_common.h`, `sanitizer_interface_internal.h`, `sanitizer_libc.h`, and `sanitizer_mutex.h`. It depends on Zircon syscalls for clocks, VMAR/VMO, futexes, CPRNG, and process handles.

## Integration Points
This file replaces generic POSIX file/report behavior on Fuchsia. Sanitizer tools call `InitShadowBounds` when shadow memory is ready. Fuchsia-specific startup supplies argv, environment, and stack information before module constructors run.

## Risks
Several functions are intentionally unsupported or stubbed, including `internal_dlinfo`, register dumps, process maps, `TryMemCpy`, RSS, and thread creation/join. The sanitizer heap VMAR fallback path must unmap from the correct VMAR. Address-space rounding and reserved-range accounting must match Zircon behavior.

## Test/Build Signals
Fuchsia builds should compile only under `SANITIZER_FUCHSIA`. Platform tests should cover startup hook ordering, log writing, anonymous and aligned mmap/unmap, reserved range map/unmap, futex wait/wake, environment lookup, random bytes, and shadow-bound initialization.
