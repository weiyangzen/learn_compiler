# Research: sources/llvm-project/compiler-rt/lib/asan/asan_fake_stack.cpp

## Purpose
This file implements ASan's fake stack allocator, which delays reuse of stack frames to detect stack-use-after-return. It also exposes compiler runtime hooks for fake-stack malloc/free and alloca poisoning.

## Important APIs/Data Structures
The implementation centers on `FakeStack`, `FakeFrame`, TLS `fake_stack_tls`, and exported functions such as `__asan_stack_malloc_N`, `__asan_stack_free_N`, `__asan_get_current_fake_stack`, `__asan_addr_is_in_fake_stack`, `__asan_alloca_poison`, and `__asan_allocas_unpoison`.

## Control Flow
`FakeStack::Create()` mmaps padded storage and aligns frame space. `Allocate()` walks class flags round-robin, records `real_stack`, and saves a pointer to the allocation flag in the frame redzone. `OnMalloc()` unpoisons the requested frame bytes and poisons the right redzone; `OnFree()` clears the flag and poisons the frame with use-after-return magic. `HandleNoReturn()` marks the fake stack for `GC()`, which releases frames below the current real stack pointer.

## Dependencies
It uses `asan_allocator.h`, `asan_poisoning.h`, `asan_thread.h`, shadow mapping macros, runtime flags, and real `memset`.

## Integration Points
Compiler instrumentation calls the generated stack malloc/free functions. Thread objects own or create fake stacks, and public introspection APIs help tests and symbolization.

## Risks
Correctness depends on geometry matching the header and exactly eleven size classes. Signal safety relies on non-atomic flag access assumptions. Alternate stacks, `makecontext`, or unusual unwinding can leave stale frames until GC.

## Test/Build Signals
Use-after-return, no-return unwinding, alloca redzone, and `__asan_addr_is_in_fake_stack` tests are primary signals. Platform TLS guards limit coverage to Linux non-Android and Fuchsia fast paths.
