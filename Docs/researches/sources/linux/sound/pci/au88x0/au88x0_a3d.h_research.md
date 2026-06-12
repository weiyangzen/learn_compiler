# Research: sources/linux/sound/pci/au88x0/au88x0_a3d.h

## Purpose
`au88x0_a3d.h` defines the data model and register map for the Vortex A3D spatial processing block. It is the contract used by `au88x0_a3d.c` to address A3D source, slice, HRTF, ITD, gain, atmospheric, and control registers.

## Important APIs/Data Structures
The file defines `HRTF_SZ` as `0x38` and `DLINE_SZ` as `0x28`, then aliases fixed-size arrays such as `a3d_Hrtf_t`, `a3d_ItdDline_t`, `a3d_atmos_t`, `a3d_LRGains_t`, `a3d_Itd_t`, and `a3d_Ild_t`. `a3dsrc_t` stores the owning `vortex_t` pointer, source and slice indices, two HRTF tables, ITD/gain/filter state, and delay-line data. Control identifiers include `CTRLID_HRTF`, `CTRLID_ITD`, `CTRLID_ILD`, `CTRLID_FILTER`, and `CTRLID_GAINS`.

## Control Flow
The header has no executable flow. Its address macros drive all A3D register accesses in `au88x0_a3d.c`: `a3d_addrA(slice, source, reg)` selects bank A source registers, `a3d_addrB(slice, source, reg)` selects bank B source registers, and `a3d_addrS(slice, reg)` selects slice-level registers.

## Dependencies
The header is self-contained apart from requiring Linux integer typedefs from the surrounding driver includes. It is included by `au88x0_a3d.c` and `au88x0_core.c`.

## Integration Points
`vortex_t` contains an array of `a3dsrc_t` entries, and PCM A3D route allocation stores hardware state using this structure. The register constants must align with the ADB macros and x-talk routes used in `au88x0_core.c` and `au88x0_a3d.c`.

## Risks
The register map is reverse engineered and uses raw offsets with limited type safety. A comment labels `A3D_SLICE_DebugReserved` as dangerous. The control ID naming includes both `CTRLID_ILD` and `CTRLID_GAINS`, while the implementation uses gains controls for ILD-like behavior, which can confuse user-space expectations.

## Test/Build Signals
Compile-time signals are successful inclusion with `au88x0_a3d.c` and correct resolution of `a3dsrc_t`. Runtime validation is indirect: A3D register writes must land on valid MMIO addresses, A3D PCM allocation must reference valid `vortex->a3d[]` entries, and ALSA controls must expose consistent element IDs.
