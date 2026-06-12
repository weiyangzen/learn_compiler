# Research: sources/linux/tools/arch/riscv/include/asm/barrier.h

## Purpose
This tools header defines RISC-V memory barrier primitives for device and SMP ordering. It wraps architecture `fence` instructions and provides acquire/release helpers.

## Important APIs/Data Structures
- `mb()`, `rmb()`, and `wmb()` use `RISCV_FENCE()` with device-and-memory predecessor/successor sets.
- `smp_mb()`, `smp_rmb()`, and `smp_wmb()` use memory-only fence sets.
- `smp_store_release(p, v)` fences `rw,w` before `WRITE_ONCE`.
- `smp_load_acquire(p)` uses `READ_ONCE` followed by a `r,rw` fence.

## Control Flow
Macros expand at call sites into inline assembly fences and ordered memory operations. There is no separate runtime function.

## Dependencies
It includes `asm/fence.h` for `RISCV_FENCE()` and `linux/compiler.h` for compiler helpers such as `READ_ONCE` and `WRITE_ONCE`.

## Integration Points
Perf ring buffers, synchronization primitives, and generic Linux tools code include this through architecture barrier paths.

## Risks
Fence operand sets encode subtle ordering semantics. Weakening device barriers to memory-only barriers would break MMIO/device interactions, while overuse of full fences affects performance.

## Test/Build Signals
Successful RISC-V tools builds and concurrency tests using perf buffers are expected. Assembly inspection should show the intended `fence` operands.
