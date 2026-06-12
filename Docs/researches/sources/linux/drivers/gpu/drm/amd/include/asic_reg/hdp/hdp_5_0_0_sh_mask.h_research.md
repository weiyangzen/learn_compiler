# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/hdp/hdp_5_0_0_sh_mask.h

## Purpose

`hdp_5_0_0_sh_mask.h` defines shifts and masks for fields inside HDP 5.0.0 registers. It is intended to be used with `hdp_5_0_0_offset.h` so driver code can program HDP 5.0.0 registers by symbolic field name.

The file combines elements seen in earlier and newer HDP maps: it has surface flag fields, a `HDP_READ_CACHE_INVALIDATE` field, a richer `HDP_MEM_POWER_CTRL` layout, split GPU IOV logging, and 24-bit XDP busy status.

## Important APIs/Data Structures

The header contains only macro definitions:

- Include guard: `_hdp_5_0_0_SH_MASK_HEADER`.
- Field shift macros: `REGISTER__FIELD__SHIFT`.
- Field mask macros: `REGISTER__FIELD_MASK`.

Important field groups:

- `HDP_MMHUB_TLVL`: 3-bit HDP/XDP traffic level fields, matching HDP 4.0 widths rather than HDP 4.4.2's 4-bit masks.
- Surface and nonsurface flags: surface 0/1 read/write flags and clear fields, plus nonsurface read/write flags and clear fields.
- `HDP_HOST_PATH_CNTL`: write/read stall timers, write-combine controls, read completion buffer enable, all-surfaces disable, write-through cache disable, and linear read cache disable.
- `HDP_READ_CACHE_INVALIDATE`: single-bit read cache invalidation field.
- `HDP_MISC_CNTL`: flush/invalidate, idle hysteresis, outstanding write count, multiple reads, raw address CAM enable, early write ack, simultaneous reads/writes, FED and atomic FED, SYSHUB priority, MMHUB write burst control, all-function cacheline invalidation, pending write tag checks, variable/adaptive cacheline size, and write burst size.
- `HDP_MEM_POWER_CTRL`: IPH and RC memory power enable, light sleep, deep sleep, shutdown, idle hysteresis, recovery delay, and power-down delay fields.
- `HDP_EDC_CNT`: four 2-bit SED counters, `MEM0` through `MEM3`.
- `HDP_MEMIO_*`: MEMIO send/op/byte-enable/strobe/address-upper/error-clear/VF/VFID/status/data fields.
- `HDP_XDP_*`: direct-to-HDP flush and BAR update fields, reserved slots, P2P mailbox and BAR fields, host/MC config, FIFO override/P2P read enable, flush and busy status, sticky status/W1C, BAR high address packing, framebuffer base, split GPU IOV violation logs, and MMHUB error bits.

## Control Flow

This header has no executable code. The only conditional behavior is the include guard.

Driver code supplies the control flow by reading or composing register values with these macros. For example, it can set `HDP_MISC_CNTL__FLUSH_INVALIDATE_CACHE_MASK`, poll `HDP_XDP_BUSY_STS__BUSY_BITS_MASK`, or decode `HDP_XDP_GPU_IOV_VIOLATION_LOG__VFID_MASK`.

## Dependencies

There are no includes. The file depends on matching HDP 5.0.0 offsets and register access helpers supplied outside this header.

Consumers must preserve bits not covered by the field being changed, especially for control registers that combine cache, ordering, power, and diagnostic behavior.

## Integration Points

Integration points include:

- Cache management through `HDP_READ_CACHE_INVALIDATE`, `HDP_HOST_PATH_CNTL`, and `HDP_MISC_CNTL`.
- Surface/nonsurface access tracking through flag and clear masks.
- Power and clock management through `HDP_MEM_POWER_CTRL` and `HDP_CLK_CNTL`.
- MEMIO operations through `HDP_MEMIO_CNTL`, `HDP_MEMIO_STATUS`, and data fields.
- P2P setup through the XDP mailbox address fields, P2P BAR fields, BAR high address register, and framebuffer base.
- Error handling through `HDP_XDP_STICKY`, `HDP_XDP_GPU_IOV_VIOLATION_LOG`, `HDP_XDP_GPU_IOV_VIOLATION_LOG2`, and `HDP_XDP_MMHUB_ERROR`.

Version-specific details matter: `HDP_XDP_GPU_IOV_VIOLATION_LOG__VFID_MASK` is `0x01F00000L`, giving a wider VFID field than the HDP 4.4.2 mask in this work item.

## Risks

- HDP 5.0.0 uses 3-bit `HDP_MMHUB_TLVL` fields while HDP 4.4.2 uses 4-bit masks. Sharing field values without checking the selected header can truncate or overprogram traffic levels.
- `HDP_XDP_BUSY_STS__BUSY_BITS_MASK` covers 24 bits. Polling code that uses an older 18-bit mask can miss busy conditions.
- W1C sticky fields require careful write values to avoid clearing diagnostic state accidentally.
- The split IOV log layout requires reading both violation-log registers; reading only the first loses the initiator ID.
- Cache and power control fields affect hardware ordering and wake behavior; incorrect sequencing can create timeouts or stale memory visibility.

## Test/Build Signals

Compile signals include successful resolution of all HDP 5.0.0 `*_SHIFT` and `*_MASK` symbols used by consumers and absence of references to fields not present in this header.

Runtime signals include:

- Cache invalidation and XDP flush operations complete with `HDP_XDP_BUSY_STS` clearing.
- MEMIO read/write status bits set as expected and error bits remain clear.
- Surface/nonsurface flags and clear bits behave predictably.
- IOV violation handling decodes address/opcode/VF/VFID from the first log and initiator ID from the second log.
- Power and clock override changes do not introduce GPU bring-up or resume failures.
