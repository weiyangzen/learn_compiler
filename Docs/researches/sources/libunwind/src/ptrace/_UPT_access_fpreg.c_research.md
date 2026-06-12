# Research: sources/libunwind/src/ptrace/_UPT_access_fpreg.c

## Purpose
Implements remote floating-point register access for libunwind-ptrace. It is the ptrace-side counterpart to scalar register access and is responsible for moving `unw_fpreg_t` values into or out of a stopped process.

## Important APIs/Data Structures
Main API is `_UPT_access_fpreg(...)`. Important data includes `struct UPT_info`, `_UPT_reg_offset[]`, and host-specific FP register-set layouts such as `fpregset_t`.

## Control Flow
Chooses a ptrace strategy by feature macro. The `PTRACE_PEEKUSER/POKEUSER` path transfers an FP value word-by-word using offsets from `_UPT_reg_offset[]`. The `PT_GETFPREGS` path fetches the entire FP register set, validates that the requested register is in the supported FP range for the active architecture, copies one register field in or out, and writes the whole set back on updates.

## Dependencies
Depends on `_UPT_internal.h`, `_UPT_reg_offset[]`, ptrace feature macros, and host-architecture register layouts.

## Integration Points
Installed in `_UPT_accessors` and used by any remote unwind or resume path that needs FP register contents.

## Risks
Main risks are host-layout drift, architecture-specific range mistakes, and mismatch between `_UPT_reg_offset[]` and the running kernel ABI. Unsupported targets fail with `-UNW_EBADREG` or `#error`.

## Test/Build Signals
Build signal is whichever ptrace strategy compiles for the host. Runtime signal requires remote FP register round-trip tests on supported targets.
