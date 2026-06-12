# Research: sources/linux/arch/mips/include/asm/octeon/cvmx-asm.h

## Purpose
This header defines low-level Octeon assembly primitives used as memory barriers, cache operations, population-count helpers, and hardware-register reads. It is the thin portability layer between higher-level CVMX code and MIPS/Octeon-specific instructions.

## Important APIs/Data Structures
- Barrier macros: `CVMX_SYNC`, `CVMX_SYNCW`, `CVMX_SYNCIO`, `CVMX_SYNCIOBDMA`, `CVMX_SYNCIOALL`, `CVMX_SYNCWS`, `CVMX_SYNCS`.
- Cache helpers: `CVMX_PREPARE_FOR_STORE`, `CVMX_DONT_WRITE_BACK`, `CVMX_CACHE`, `CVMX_CACHE_LCKL2`, `CVMX_CACHE_WBIL2`, `CVMX_CACHE_WBIL2I`, `CVMX_CACHE_LTGL2I`.
- Instruction wrappers: `CVMX_POP`, `CVMX_DPOP`, `CVMX_RDHWR`, `CVMX_RDHWRNV`.
- `CVMX_SYNCW_STR` exposes the barrier sequence for use inside larger inline assembly blocks.

## Control Flow
The main decision point is preprocessor selection on `__OCTEON__`. Octeon-aware toolchains emit `syncw` and `synciobdma`, while generic assemblers fall back to standard `sync` or `nop` forms so builds remain legal off the Cavium compiler path.

## Dependencies
- Includes `<asm/octeon/octeon-model.h>`.
- Depends on the target assembler accepting the emitted MIPS/Octeon instructions.
- Higher-level code relies on these macros without directly including architecture-specific opcodes itself.

## Integration Points
- Used by queueing, allocator, and device-driver code that needs ordering around CSR or I/O writes.
- Cache helpers matter for DMA-visible buffers and L2 state management.
- `RDHWR` and population-count wrappers are building blocks for per-core and bitmap logic elsewhere in the Octeon stack.

## Risks
- `CVMX_SYNCW` intentionally emits two `syncw` instructions because of CN3XXX errata; replacing it with a single barrier would be a behavioral regression.
- Some macros are marked deprecated, so new code should avoid depending on them for long-term API stability.
- Using these on the wrong architecture or with mismatched assembler support fails at compile time or, worse, changes ordering guarantees.

## Test/Build Signals
- Successful MIPS/Octeon compilation is the primary build signal.
- Good runtime signals are correct SMP ordering, absence of DMA coherency bugs, and disassembly showing the expected `syncw`/`sync` sequence for the chosen toolchain path.
