# Research: sources/llvm-project/bolt/runtime/common.h

## Purpose

`common.h` is the shared freestanding support header for BOLT runtime libraries. It supplies minimal platform types, constants, libc-like memory/string helpers, syscall header selection, reporting helpers, parsing helpers, signal-aware locking, and alignment support without depending on the host C or C++ runtime.

## Important APIs and Data Structures

- Platform setup includes Linux includes plus generated `config.h`, optional `elf.h`, and Apple fallback typedefs for integer and size types.
- Local constants define protection flags, mmap flags, seek modes, open flags, and `MAP_FAILED`.
- Freestanding C symbols `memcpy`, `memmove`, `memset`, and `memcmp` satisfy compiler-emitted calls.
- Runtime structs include `dirent64`, `UtsNameTy`, and `timespec`.
- Architecture-specific syscall wrappers are included through `sys_aarch64.h`, `sys_riscv64.h`, or `sys_x86_64.h`.
- Helpers include `intToStr()`, `strCopy()`, `strnCmp()`, `strLen()`, `strStr()`, `reportNumber()`, `report()`, `hexToLong()`, `scanUInt32()`, `reportError()`, `assert()`, and `alignTo()`.
- `Mutex`, `Lock`, and `TryLock` implement small atomic spin locks, with `Lock` temporarily blocking signals.

## Control Flow

The header selects platform type definitions first, then defines OS constants used by syscall wrappers and runtime source files. It provides simple implementations for memory routines that the compiler may emit implicitly. After architecture dispatch, helper routines convert values to strings, copy and compare strings, parse hex or decimal values, and write diagnostics directly through `__write`.

`assert()` exits immediately on Android and otherwise emits a formatted message before exiting. `Lock` blocks all signals, spins until a `Mutex` can be acquired, and restores the previous signal mask in the destructor. `TryLock` retries a bounded number of times and is used where losing a counter update is preferable to blocking.

## Dependencies

The header depends on generated `config.h`, optional system `elf.h`, architecture syscall wrapper headers, compiler builtins for atomic test-and-set/clear, and Linux or Apple target macros. It intentionally avoids libc function calls except for symbols it defines itself.

## Integration Points

Both `instr.cpp` and `hugify.cpp` include this header. The syscall wrappers it selects are the only OS interface for profile dumping, mmap-based counter storage, huge-page advice, process monitoring, and file discovery. The string and reporting helpers define the formatting behavior for runtime diagnostics and fdata emission.

## Risks

Because this header defines `memcpy`, `memmove`, `memset`, and `memcmp` in a header, it is intended for the small runtime build model and could cause duplicate definitions if included in unrelated multi-object contexts. `memmove()` computes `s += Len - 1` even for zero length in the backward branch, so callers should avoid relying on edge-case behavior outside current usage. Constants are hand-defined and must match target OS ABIs. Locking relies on direct signal-mask syscalls and atomic builtins, so ABI mismatch in syscall wrappers can break concurrency safety.

## Test and Build Signals

Build signals include successful freestanding compilation for Linux x86_64, aarch64, riscv64, and supported Apple paths. Runtime signals include correct direct-syscall diagnostics, successful profile file writes, correct parsing of `/proc` and kernel strings, no unexpected libc dependencies in the archives, and no deadlocks or signal reentrancy during profile dumping.
