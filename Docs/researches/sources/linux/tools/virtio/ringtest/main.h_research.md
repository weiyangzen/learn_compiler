# Research: sources/linux/tools/virtio/ringtest/main.h

## Purpose
Shared interface and low-level helpers for ringtest benchmark implementations.

## Important APIs/data structures
Declares backend functions (`alloc_ring`, `add_inbuf`, `use_buf`, notification controls), timing helpers, `READ_ONCE`/`WRITE_ONCE`, barriers, and benchmark constants.

Observed top-level signals: `#define MAIN_H`, `#define VMEXIT_CYCLES 500`, `#define VMENTRY_CYCLES 500`, `#define VMEXIT_CYCLES 200`, `#define VMENTRY_CYCLES 200`, `static inline void wait_cycles(unsigned long long cycles)`, `static inline void wait_cycles(unsigned long long cycles)`, `static inline void wait_cycles(unsigned long long cycles)`, `static inline void vmexit(void)`, `static inline void vmentry(void)`, `static inline void busy_wait(void)`, `void __read_once_size(const volatile void *p, void *res, int size)`.

## Control flow
Included by both `main.c` and backend implementations so the common control loop can call each backend through the same API.

## Dependencies
Uses assertions, booleans, optional x86 intrinsics, compiler barriers, and architecture-specific wait-cycle helpers.

## Integration points
Acts as the ABI between ringtest common code and all ring backend files.

## Risks
The API is intentionally global and stateful; backend implementations must keep semantics aligned or benchmark comparisons become invalid.

## Test/build signals
All ringtest variants compiling is the main compatibility check for this header.
