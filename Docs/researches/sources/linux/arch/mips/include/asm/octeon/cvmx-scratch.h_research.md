# Research: sources/linux/arch/mips/include/asm/octeon/cvmx-scratch.h

## Purpose
`cvmx-scratch.h` provides typed accessors for the processor-local scratchpad memory region used by Octeon software for fast per-core temporary storage and IOBDMA return data.

## Important APIs/data structures
- `CVMX_SCRATCH_BASE` defines the virtual base of local scratch memory.
- Read helpers: `cvmx_scratch_read8/16/32/64()`.
- Write helpers: `cvmx_scratch_write8/16/32/64()`.
- There are no structs; the API is a thin typed wrapper over raw addresses.

## Control flow
- Every helper computes `CVMX_SCRATCH_BASE + address`, casts it with `CASTPTR()`, and performs a volatile load or store of the requested width.
- There is no bounds checking, alignment enforcement, or synchronization beyond the volatile access itself.

## Dependencies
- Depends on `CASTPTR()` being defined by the includer, typically through `cvmx.h`.
- Uses fixed-width integer typedefs.

## Integration points
- Used by POW async work requests and any other Octeon code that uses local scratch for DMA completions or per-core temporary state.
- Works with `cvmx_send_single()`/IOBDMA flows where hardware writes back into scratchpad.

## Risks
- Scratch addresses are byte offsets with no validation; callers can clobber unrelated scratch contents easily.
- Width/alignment mismatches are the caller's responsibility.
- Scratch memory is core-local, so assuming cross-core visibility would be incorrect.

## Test/build signals
- Header-only inline accessors; build success depends on the surrounding CVMX macro environment.
- No self-test or guard rails are present, and I did not run a hardware or kernel test that exercises scratchpad accesses.
