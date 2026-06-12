# Research: sources/linux/drivers/media/platform/qcom/camss/camss-csid-4-1.c

## Purpose

This file implements CSID hardware operations for Qualcomm CSID version 4.1. It configures CID LUT entries, RDI/ISPIF routing, the legacy test generator, reset, and IRQ handling for older CAMSS pipelines.

## Important APIs/Data Structures

- Register macros define core control, CID LUT/config, IRQ, reset command, and test-generator register offsets for the 4.1 layout.
- `csid_configure_stream()` programs core control, VC/CID mapping, decode/plain format selection, RDI/ISPIF enable bits, and test generator state.
- `csid_configure_testgen_pattern()` stores the selected payload mode.
- `csid_subdev_init()` enables the gen1-supported test-pattern menu.
- `csid_ops_4_1` exposes the file's callbacks to common CSID code.

## Control Flow

- Common `csid_set_stream()` invokes `configure_stream()` when virtual-channel configuration needs updating.
- Stream enable writes one CID LUT/config entry per enabled VC, configures test generator registers if enabled, and enables the stream path.
- Stream disable clears the relevant RDI/ISPIF and test-generator state.
- Reset writes `CAMSS_CSID_RST_CMD`, waits for reset completion signaled by the ISR, and fails on timeout.
- The ISR reads and clears IRQ status, triggers IRQ clear command, and completes reset wait when reset-done is observed.

## Dependencies

- Includes `camss-csid.h`, `camss-csid-gen1.h`, and `camss.h`.
- Uses the common CSID format metadata and gen1 decode/plain format constants.
- Relies on `completion` for reset synchronization and MMIO writes for register programming.

## Integration Points

- Common `camss-csid.c` registers the subdev, controls, power, clocks, and media links; this file supplies only hardware-specific callbacks.
- Test-pattern controls created by common code use this file's testgen configuration callback and mode count.
- RDI and ISPIF routing must match the rest of the CAMSS graph for older SoCs.

## Risks

- The 4.1 register layout differs from 4.7 by offsets, so accidental sharing of constants would program the wrong registers.
- Test generator and live CSIPHY input are mutually exclusive at the common link-control layer; bypassing that would create invalid stream sources.
- Reset wait depends on IRQ clear/mask sequencing.

## Test/Build Signals

- Build should compile `csid_ops_4_1` and resolve gen1 decode/plain constants.
- Runtime tests should verify reset completion, test-pattern enable/disable, VC-to-CID routing, and RDI/ISPIF output on a 4.1-resource platform.
