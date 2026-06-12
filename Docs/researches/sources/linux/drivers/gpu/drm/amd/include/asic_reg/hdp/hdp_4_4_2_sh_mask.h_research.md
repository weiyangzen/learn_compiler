# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/hdp/hdp_4_4_2_sh_mask.h

## Purpose

`hdp_4_4_2_sh_mask.h` defines bitfield shifts and masks for HDP 4.4.2 registers. It is the field-level companion to `hdp_4_4_2_offset.h`.

The header captures HDP 4.4.2-specific field layout changes relative to earlier HDP versions. It adds surface read/write flag fields, changes memory power control from a simple light-sleep register to a richer `HDP_MEM_POWER_CTRL` layout, widens selected status fields, splits IOV logging, and adds override/FED-related fields in MMHUB and MMHUB error handling.

## Important APIs/Data Structures

The file contains only preprocessor macros:

- Include guard: `_hdp_4_4_2_SH_MASK_HEADER`.
- `REGISTER__FIELD__SHIFT` definitions.
- `REGISTER__FIELD_MASK` definitions.

Key field groups include:

- `HDP_MMHUB_TLVL`: traffic level fields for HDP, XDP, and XDP mailbox. In this header the masks are 4 bits wide, for example `HDP_WR_TLVL_MASK` is `0x0000000FL`.
- Surface flags: `HDP_SURFACE_WRITE_FLAGS`, `HDP_SURFACE_READ_FLAGS`, `HDP_SURFACE_WRITE_FLAGS_CLR`, and `HDP_SURFACE_READ_FLAGS_CLR`, each defining fields for surface 0 and surface 1.
- Nonsurface flags: write/read flags and clear fields.
- `HDP_HOST_PATH_CNTL`: stall timers, write-combine controls, 64-byte write combine, and all-surfaces disable. This HDP 4.4.2 header does not define the write-through cache disable or linear read cache disable bits that exist in some other versions.
- `HDP_MISC_CNTL`: idle hysteresis, atomic buffer protection, raw address CAM enable, early write ack controls, simultaneous reads/writes, channel priority, read buffer watermark, SRAM ECC, FED controls, MMHUB burst and pending tag checks.
- `HDP_MEM_POWER_CTRL`: separate IPH and RC memory power control fields for power control enable, light sleep, deep sleep, shutdown, idle hysteresis, recovery delay, and power-down delay.
- `HDP_MMHUB_CNTL`: RO, GCC, and snoop fields plus override bits.
- `HDP_CLK_CNTL`: register clock control plus IPH/RC memory clock override, DBUS, dynamic, XDP, and HDP clock overrides.
- `HDP_XDP_*`: direct-to-HDP flush, P2P mailbox/BAR fields, host and MC configuration, FIFO override/P2P read enable, flush counters, busy/sticky status, BAR high address packing, framebuffer base, split GPU IOV logs, and MMHUB response/nack/FED errors.

## Control Flow

No executable control flow exists in this file. The only conditional mechanism is the include guard.

Consumers use the macros in normal register programming flows: read a register, apply masks and shifts to extract values, modify fields, and write the result back. For status and write-one-to-clear fields, the external code must respect the hardware semantics; this header only names the bit positions.

## Dependencies

There are no include dependencies. The header depends on consumers selecting compatible HDP 4.4.2 offsets from `hdp_4_4_2_offset.h`.

Because masks are generated constants, type correctness and reserved-bit preservation are the responsibility of the surrounding C code and register helper macros.

## Integration Points

This file integrates with:

- Surface and nonsurface tracking paths through flag and clear masks.
- Cache/order control through `HDP_HOST_PATH_CNTL` and `HDP_MISC_CNTL`.
- Power management through `HDP_MEM_POWER_CTRL`, including distinct IPH and RC memory sub-block controls.
- MMHUB request attribute programming through `HDP_MMHUB_CNTL`, `HDP_XDP_HDP_MBX_MC_CFG`, and `HDP_XDP_HDP_MC_CFG`.
- XDP/P2P setup through mailbox address, BAR config, BAR entries, BAR high bits, and framebuffer location masks.
- Error reporting through `HDP_XDP_STICKY`, `HDP_XDP_GPU_IOV_VIOLATION_LOG`, `HDP_XDP_GPU_IOV_VIOLATION_LOG2`, and `HDP_XDP_MMHUB_ERROR`.

HDP 4.4.2-specific integration differences include the split `INITIATOR_ID` field in `HDP_XDP_GPU_IOV_VIOLATION_LOG2` and `HDP_XDP_MMHUB_ERROR` FED bits for HDP BUSER/RUSER.

## Risks

- Reusing HDP 4.0 field assumptions is unsafe. Traffic level masks are wider, memory power fields are different, and some cache disable fields are absent.
- The `HDP_XDP_BUSY_STS__BUSY_BITS_MASK` is `0x00FFFFFFL`, wider than HDP 4.0's `0x0003FFFFL`; code that truncates busy bits may miss active sub-blocks.
- `HDP_XDP_GPU_IOV_VIOLATION_LOG` no longer carries `INITIATOR_ID`; it is moved to `HDP_XDP_GPU_IOV_VIOLATION_LOG2`.
- Write-one-to-clear sticky fields can lose diagnostic data if written with a read/modify/write pattern not designed for W1C behavior.
- Power and clock override fields can cause hangs or power regressions if programmed without matching hardware sequencing.

## Test/Build Signals

Compile-time signals include successful resolution of HDP 4.4.2 `*_SHIFT` and `*_MASK` symbols and no accidental references to HDP 4.0-only fields such as `HDP_MEM_POWER_LS`.

Runtime signals include:

- Correct interpretation of surface and nonsurface flags.
- No stuck busy bits after direct-to-HDP flush operations.
- Stable behavior when enabling memory power control or clock overrides.
- Correct split decoding of GPU IOV violation address/opcode/VF/VFID and initiator ID.
- MMHUB error handling recognizes the FED bits introduced in this generation.
