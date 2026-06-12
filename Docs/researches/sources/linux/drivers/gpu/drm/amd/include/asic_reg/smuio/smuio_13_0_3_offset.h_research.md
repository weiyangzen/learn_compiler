# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/smuio/smuio_13_0_3_offset.h

## Purpose
`smuio_13_0_3_offset.h` defines the SMUIO 13.0.3 register offset table. It maps symbolic `reg...` names to register offsets and pairs each register with a `..._BASE_IDX` selector used by AMDGPU register-access macros.

## Important APIs/data structures
- Header guard: `_smuio_13_0_3_OFFSET_HEADER`.
- Reset block at base address `0x5a300`: `regSMUIO_MP_RESET_INTR` and `regSMUIO_SOC_HALT`, both with base index `1`.
- TSC block at base address `0x5a8a0`: power-good gap, golden TSC increment/count, SOC golden TSC shadow, and `regSOC_GAP_PWROK`, all with base index `2`.
- Software timer block at base address `0x5ac70`: virtual reset request, two display-timer control/debug register pairs, global timer control, and `regPWR_IH_CONTROL`, all with base index `2`.
- Misc block at base address `0x5a000`: `regSMUIO_MCM_CONFIG` with base index `1`, plus IP discovery and eight scratch registers with base index `2`.
- GPIO block at base address `0x5a500`: GPIO pad state/control, pinstrap, interrupt status/ack/enable/type/polarity, PCC GPIO select, SMIO select/control, and MP interrupt status registers, all with base index `1`.

## Control flow
There is no executable control flow. Including code chooses a symbolic register, passes its offset and base index into the SOC15 register-access path, then applies field masks from the matching shift/mask header. The register order follows hardware address blocks, so consumers can reason from reset and timing registers through misc identity registers and then GPIO/SMIO control.

## Dependencies
This header is self-contained C preprocessor data. It depends on the SMUIO 13.0.3 address map being correct and on callers pairing it with `smuio_13_0_3_sh_mask.h` for field interpretation. The `BASE_IDX` values are part of the contract with the register-access layer; they are not interchangeable with adjacent SMUIO revisions.

## Integration points
The offsets are used by SMUIO 13.0.3 driver code that reads package topology from `SMUIO_MCM_CONFIG`, observes or controls reset/halt state, uses golden TSC and power-good timing registers, services display-timer power interrupts, or configures GPIO/SMIO pin and interrupt behavior. The file is also an integration boundary between generated ASIC register descriptions and hand-written AMDGPU code.

## Risks
- A correct register name with the wrong `BASE_IDX` can access a different hardware aperture while still compiling.
- The file has no type checking; consumers can accidentally combine these offsets with masks from another SMUIO version.
- `regPWR_VIRT_RESET_REQ` is present in 13.0.3 but not in the listed 13.0.6 offset file, so cross-version code must guard revision-specific access.
- GPIO interrupt and acknowledge registers sit close together; incorrect offset use can miss or clear events unintentionally.

## Test/build signals
Build confidence comes from successful inclusion in SMUIO 13.0.3 code and resolution of all referenced `reg...` and `..._BASE_IDX` macros. Static review should compare offset/base-index pairs against the matching shift/mask file's register list. Runtime signals include plausible die/socket/package reads, stable scratch-register access, expected display-timer interrupt routing, and correct GPIO interrupt selection on 13.0.3 hardware.
