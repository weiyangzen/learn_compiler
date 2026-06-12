# Research: sources/libunwind/src/ptrace/_UPT_internal.h

## Purpose
Internal contract header for libunwind-ptrace. It collects low-level host headers, defines the opaque state object shared by ptrace helpers, and declares the shared register-offset table.

## Important APIs/Data Structures
Most important definition is `struct UPT_info`, which stores the traced PID and cached `elf_dyn_info edi`. It also declares `extern const int _UPT_reg_offset[UNW_REG_LAST + 1]`.

## Control Flow
No runtime control flow; it shapes the shared data model and available host interfaces for all `_UPT_*` translation units.

## Dependencies
Depends on `config.h`, host ptrace/procfs headers, `libunwind-ptrace.h`, `libunwind_i.h`, and standard C headers.

## Integration Points
Every ptrace source in this subset integrates through this header because all of them pass around `UPT_info` and many of them need `_UPT_reg_offset[]`.

## Risks
Main risks are portability and ABI drift in low-level host headers or the shared `UPT_info` layout.

## Test/Build Signals
Build signal is immediate because header incompatibilities block the whole ptrace backend.
