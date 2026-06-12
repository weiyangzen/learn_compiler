# Research: sources/llvm-project/flang-rt/lib/runtime/trampoline.cpp

## Purpose

`trampoline.cpp` implements a W^X-conscious runtime trampoline pool for internal procedure calls that need a callable address plus static-chain context. It pre-generates architecture-specific executable stubs and pairs each stub with writable trampoline data.

## Important APIs/Data Structures

- `TrampolineData` stores `calleeAddress` and `staticChainAddress` for a slot.
- `TrampolineHandle` stores the executable stub pointer and slot index returned to callers.
- `TrampolinePool` owns the global pool, executable code region, writable data region, free list, and lock.
- Public APIs are `RTDEF(TrampolineInit)`, `RTDEF(TrampolineAdjust)`, and `RTDEF(TrampolineFree)`.
- `TRAMPOLINE_ARCH_SUPPORTED` gates support to x86-64 and AArch64.

## Control Flow

`TrampolinePool::instance` lazily constructs a single global pool with double-checked atomic loading and a runtime lock.

The first allocation initializes the pool: it reads `FLANG_TRAMPOLINE_POOL_SIZE`, allocates the writable data region, maps writable code memory, generates one stub per slot, flushes the instruction cache, changes code pages to executable/non-writable, initializes the free list, and marks the pool initialized.

Allocation pops a free slot, writes callee/static-chain addresses into the data entry, allocates a handle, and returns it. `TrampolineAdjust` converts the handle to the executable code pointer. Freeing poisons the data entry to null, pushes the slot back onto the free list, and frees the handle.

Stub generation emits machine code directly. x86-64 stubs load the data-entry address into `r11`, load the static chain into `r10`, and jump through the callee pointer. AArch64 stubs load the data-entry address literal, load static chain into `x15`, load callee into `x17`, and branch.

## Dependencies

- Runtime `Lock`, `CriticalSection`, memory allocation, `Terminator`, and freestanding memory functions.
- Platform mapping APIs: `VirtualAlloc`/`VirtualProtect` on Windows, `mmap`/`mprotect` on POSIX, `/dev/zero` fallback, and Apple Silicon `MAP_JIT` plus `pthread_jit_write_protect_np`.
- Instruction-cache flush APIs: `FlushInstructionCache`, `sys_icache_invalidate`, or `__builtin___clear_cache`.
- `flang/Runtime/trampoline.h` and `flang-rt/runtime/trampoline.h` define public ABI and trampoline data constants.

## Integration Points

- Lowering for safe internal-procedure trampolines calls `TrampolineInit`, passes the resulting handle through `TrampolineAdjust` to get a procedure pointer, and later calls `TrampolineFree`.
- The environment variable `FLANG_TRAMPOLINE_POOL_SIZE` provides user-level capacity tuning.
- The pool deliberately uses Flang runtime locking/allocation rather than STL or platform mutex abstractions.
- Unsupported architectures compile but crash with a diagnostic if the trampoline API is used.

## Risks

- The pool is fixed-size after initialization; exhaustion is fatal.
- Stub bytes are architecture and ABI specific. Static-chain register assumptions must match code generation.
- Code and data regions are never released for the lifetime of the process.
- Freeing poisons data but does not invalidate outstanding function pointers; a dangling call should trap by jumping to null, but behavior is still undefined at the language level.
- W^X behavior is platform-sensitive, especially Apple Silicon hardened runtime and POSIX mapping flags.

## Test/Build Signals

- Architecture-specific tests should allocate a trampoline, adjust it, call through it to a known callee/static-chain pair, and free it.
- Capacity tests should set a small `FLANG_TRAMPOLINE_POOL_SIZE` and verify exhaustion diagnostics in a subprocess.
- Security/build tests should verify code pages are executable and non-writable after initialization on supported platforms.
- Unsupported architecture builds should compile and produce the intended runtime diagnostic if the API is invoked.
