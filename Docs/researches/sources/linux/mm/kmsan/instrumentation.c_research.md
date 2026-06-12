# Research: sources/linux/mm/kmsan/instrumentation.c

## Purpose

`instrumentation.c` implements the compiler ABI that Clang's `-fsanitize=kernel-memory` instrumentation expects. It provides `__msan_*` entry points for metadata pointer lookup, inline assembly stores, memory intrinsics, origin chaining, stack alloca poisoning, warnings, and access to the per-context parameter/return metadata TLS.

## Important APIs/Data Structures

- Metadata pointer APIs: `__msan_metadata_ptr_for_load_n()`, `__msan_metadata_ptr_for_store_n()`, and generated fixed-size load/store variants for 1, 2, 4, and 8 bytes.
- `struct shadow_origin_ptr` returns paired shadow and origin pointers to instrumented code.
- `__msan_instrument_asm_store()` unpoisons outputs of inline assembly stores on a best-effort basis.
- `__msan_memmove()`, `__msan_memcpy()`, and `__msan_memset()` replace LLVM memory intrinsics and preserve return-value metadata.
- `__msan_chain_origin()`, `__msan_poison_alloca()`, `__msan_unpoison_alloca()`, `__msan_warning()`, and `__msan_get_context_state()` provide the rest of the compiler-facing runtime contract.
- `kmsan_ctx.cstate` stores parameter and return shadow/origin TLS used around instrumented calls.

## Control Flow

Metadata pointer functions save user-access state, call `kmsan_get_shadow_origin_ptr()`, and return either real metadata or dummy pages. Assembly-store handling rejects userspace or untracked addresses, caps huge sizes, and unpoisons destination metadata because the compiler cannot see the write.

The memory intrinsic wrappers first execute the real `__memmove`, `__memcpy`, or `__memset`. If KMSAN is active, they enter runtime, propagate metadata for copies or unpoison memset destinations, then restore return metadata based on the destination argument. Alloca poisoning builds a special Stack Depot origin containing the local variable descriptor and caller PCs, then poisons the stack range. `__msan_warning()` delegates report emission for undefined behavior caused by an uninitialized value.

## Dependencies

This file depends on Clang's KMSAN ABI names, `linux/kmsan_string.h` low-level memory routines, user access save/restore, Stack Depot, compiler return-address builtins, KMSAN context layout from `linux/kmsan_types.h`, and metadata operations from `core.c`/`shadow.c`.

## Integration Points

Every instrumented kernel translation unit may call these symbols. The Makefile deliberately keeps this file uninstrumented while exporting the `__msan_*` symbols. It bridges compiler-generated shadow/origin propagation with the internal runtime and with report generation.

## Risks

ABI mismatches with compiler-emitted function names or metadata layout break instrumented kernel code. Returning real metadata for invalid userspace or untracked addresses can fault, while returning dummy metadata for tracked addresses can hide bugs. Memory intrinsic wrappers must preserve return metadata or callers see corrupted shadow state. Alloca descriptors are compiler-provided strings, so reporting depends on their lifetime and format.

## Test/Build Signals

KUnit tests exercise stack variable poisoning, parameter propagation, printk checks, memcpy/memset behavior, origin chains, and explicit warnings through normal compiler instrumentation. Build signals include exported `__msan_*` symbols, no missing-prototype warnings because prototypes are local, and no recursive sanitizer instrumentation on this runtime object.
