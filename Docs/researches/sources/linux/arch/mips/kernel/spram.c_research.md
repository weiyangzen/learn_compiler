# Research: sources/linux/arch/mips/kernel/spram.c

## Purpose
- Detects and configures MIPS instruction/data scratchpad RAM (SPRAM) blocks on supported CPUs.
- Reprograms SPRAM tag base addresses and emits discovery logs.

## Important APIs/Data Structures
- Tag constants such as `SPRAM_TAG0_ENABLE`, `SPRAM_TAG0_PA_MASK`, and `SPRAM_TAG1_SIZE_MASK` encode the sample SPRAM format.
- `ispram_*` and `dspram_*` helpers load/store instruction and data SPRAM tags by temporarily enabling tag access through `ERRCTL_SPRAM`.
- `probe_spram()` iterates possible SPRAM entries, rewrites base addresses, and optionally performs a DSPRAM write/read sanity check.
- `spram_config()` selects supported CPU types and probes ISP/DSP features from Config0.

## Control Flow
- `spram_config()` checks the current CPU type, reads `Config0`, and if ISP/DSP support is advertised it probes instruction and data SPRAM separately.
- `probe_spram()` reads tag pairs, infers region size, aligns and programs a new base, rereads tags to confirm, and prints the resulting physical address/size.

## Dependencies
- Depends on CP0 ErrCtl/Tag registers, cache tag operations, hazard barriers, CPU type detection, and low-level CKSEG mappings.

## Integration Points
- Intended for early platform/CPU initialization when SPRAM regions need to be discovered and relocated.
- Exposes no generic API beyond `spram_config()`.

## Risks
- The tag interpretation is explicitly based on a particular SPRAM sample implementation, so unsupported encodings may mis-detect or misprogram regions.
- Base addresses are noted as Malta-specific in `spram_config()`, which limits portability.
- Direct test writes to DSPRAM assume the mapped region is safe to touch.

## Test/Build Signals
- Build signal is the single exported entry point `spram_config()`.
- Runtime validation is the probe log output and, for DSPRAM, the internal write/readback sanity check.
