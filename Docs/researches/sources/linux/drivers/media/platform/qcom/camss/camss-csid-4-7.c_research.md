# Research: sources/linux/drivers/media/platform/qcom/camss/camss-csid-4-7.c

## Purpose

This file implements CSID hardware operations for Qualcomm CSID version 4.7. It is similar to the 4.1 implementation but uses the 4.7 register layout and supports the same legacy CID/test-generator style through `csid_ops_4_7`.

## Important APIs/Data Structures

- Register macros define 4.7-specific offsets for core control, reset, CID LUT/config, IRQ, and test generator registers.
- `csid_configure_stream()` programs enabled virtual channels into CID registers and enables RDI/ISPIF paths.
- `csid_configure_testgen_pattern()`, `csid_isr()`, `csid_reset()`, and `csid_subdev_init()` are the operation callbacks.
- `csid_ops_4_7` binds the callbacks into common CSID resource tables.

## Control Flow

- Streaming follows the common CSID flow: power/reset first, media-link setup determines `phy.en_vc`, then `csid_set_stream()` calls this file to program hardware.
- Enable configures testgen if selected, writes VC lookup and CID config for each enabled stream, and starts the path.
- Disable turns off stream state and halts RDI output.
- IRQ handling clears status and completes reset when the reset-done condition is present.
- Reset asserts the 4.7 reset command and waits for completion with the common timeout.

## Dependencies

- Uses `camss-csid.h` and `camss-csid-gen1.h` for shared structures and decode/plain format constants.
- Uses MMIO access, completion, IRQ, and kernel helpers.
- Depends on common CSID code for power, clocks, media entities, controls, and format negotiation.

## Integration Points

- Selected by CAMSS resource data for SoCs with CSID 4.7 hardware.
- Shares format tables from common CSID code, especially `csid_formats_4_7`.
- Connects to CSIPHY and downstream ISPIF/VFE paths through common media-link setup.

## Risks

- 4.7 offsets are close but not identical to 4.1; wrong ops selection would break reset, IRQ, and CID programming.
- Multiple enabled VC bits require all corresponding source-pad formats to be valid before stream configuration.
- Testgen register settings must match supported `csid_testgen_modes`.

## Test/Build Signals

- Build should include `camss-csid-4-7.o` in `qcom-camss.o`.
- Runtime signals are reset completion, no CSID IRQ storms, valid test-pattern output, and successful live capture through enabled VCs.
