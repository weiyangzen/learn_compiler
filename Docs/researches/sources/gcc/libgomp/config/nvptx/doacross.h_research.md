# Research: sources/gcc/libgomp/config/nvptx/doacross.h

## Purpose
Implements NVPTX-specific spinning for OpenMP doacross dependencies with an explicit warp-yielding load.

## Important APIs/Data Structures
- Global static `zero` provides an address for the yielding load.
- `cpu_relax()` issues `ld.cg.s32` from `zero`.
- `doacross_spin(unsigned long *addr, unsigned long expected, unsigned long cur)` waits until a dependency counter advances.

## Control Flow
- `cpu_relax` performs a cache-global load intended to create enough latency for the current warp to yield.
- `doacross_spin` first uses empty asm to inhibit compiler object-bound optimizations, then loops loading `addr[i]` where `i` is the `cpu_relax` result until `cur > expected`.

## Dependencies
- Includes `libgomp.h`.

## Integration Points
- Used by generic doacross support when compiled for NVPTX to avoid a tight register-only spin loop.

## Risks
- The unusual `addr[i]` access depends on `cpu_relax` returning a stable benign index; the intent is to thwart over-optimization rather than provide meaningful indexing.
- Performance and fairness depend on undocumented GPU scheduling behavior around long-latency loads.

## Test/Build Signals
- Build signal is NVPTX assembler acceptance of `ld.cg`.
- Runtime signal is forward progress in ordered loop dependency tests on device.
