# Research: sources/linux/drivers/gpu/drm/imagination/pvr_rogue_mips_check.h

## Purpose
This header verifies that MIPS firmware debug structures declared in `pvr_rogue_mips.h` have the exact offsets and sizes expected by firmware and diagnostic tooling.

## Important APIs/Data Structures
- `static_assert` checks for every field of `struct rogue_mips_tlb_entry`.
- `static_assert` checks for every field of `struct rogue_mips_remap_entry`.
- `static_assert` checks for key fields and total size of `struct rogue_mips_state`.

## Control Flow
There is no runtime control flow. The compiler evaluates assertions while building translation units that include `pvr_rogue_mips.h`; an ABI mismatch fails the build.

## Dependencies
- Linux `build_bug.h` for static assertion support.
- Struct declarations from `pvr_rogue_mips.h`; this file is included after those declarations.

## Integration Points
- Protects firmware crash dump and MIPS state exchange between host driver and firmware.
- Helps prevent silent ABI drift when editing `pvr_rogue_mips.h`.

## Risks
- The assertions only cover the listed structures, not every constant in `pvr_rogue_mips.h`.
- If firmware changes its ABI, this file must be updated in lockstep with the host structure definitions.

## Test/Build Signals
- The primary signal is compile failure on offset or size mismatch.
- No runtime tests are present in the listed files.
