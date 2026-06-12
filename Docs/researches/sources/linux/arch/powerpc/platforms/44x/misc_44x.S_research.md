# Research: sources/linux/arch/powerpc/platforms/44x/misc_44x.S

## Purpose
Contains two tiny assembly helpers that perform byte IO accesses while temporarily enabling AS1 data-space addressing on 44x processors.

## Important APIs/Data Structures
- `_GLOBAL(as1_readb)` and `_GLOBAL(as1_writeb)`.
- Uses `mfmsr`, `mtmsr`, `sync`, `isync`, `lbz`, and `stb`.

## Control Flow
- Save the current MSR.
- Set `MSR_DS` to switch addressing context.
- Execute the byte load or store.
- Restore the original MSR and return.

## Dependencies
- Declared in `44x.h`.
- Relies on PowerPC assembly ABI and 44x MSR semantics.

## Integration Points
- Intended for low-level board code that must touch IO through AS1 mappings.

## Risks
- Minimal helper with no error handling; misuse on the wrong mapping context could access the wrong device.
- Any calling-convention mismatch with the C prototypes would be catastrophic.

## Test/Build Signals
- Build signal is successful assembly and linkage into 44x platform code.
- Runtime signal is correct behavior of board-specific AS1 IO accesses that call these helpers.
