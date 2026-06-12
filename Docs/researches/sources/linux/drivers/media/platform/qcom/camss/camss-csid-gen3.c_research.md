# Research: sources/linux/drivers/media/platform/qcom/camss/camss-csid-gen3.c

## Purpose

This file implements third-generation Qualcomm CAMSS CSID operations for newer Titan/IFE-style hardware. It configures wrapper routing, CSI2 RX, RDI streams, register-update commands, buffer-done IRQs, reset, and exposes `csid_ops_gen3`.

## Important APIs/Data Structures

- Register macros cover wrapper I/O path config, reset config/command, IRQ commands, RUP/AUP command, top/RX/buffer-done/RDI IRQs, and RDI config/control/subsample registers.
- `IS_CSID_690()` handles SoC-version differences for CAMSS 8775P and 8300.
- `__csid_configure_wrapper()` enables internal CSID output to IFE for non-lite blocks.
- `__csid_configure_rdi_stream()` sets payload-only decode, timestamp, data type, VC/DT ID, MIPI packing, pixel-store/drop/crop flags, subsample defaults, and enable state.
- `csid_subdev_reg_update()` tracks and writes pending RUP/AUP update bits.

## Control Flow

- Stream configuration first updates wrapper routing, then loops over enabled virtual channels and configures RDI stream, CSI2 RX, and RDI start command.
- Test pattern support is disabled for gen3 by `csid_subdev_init()`, and `csid_configure_testgen_pattern()` is a stub.
- ISR clears top, CSI2 RX, buffer-done, and per-RDI IRQs. RUP-done clears update bits, and buffer-done notifies CAMSS via `camss_buf_done()`.
- Reset clears and masks reset IRQs, arms buffer-done IRQs for enabled RDI streams, writes reset configuration and command, then waits for reset completion.

## Dependencies

- Depends on `camss.h`, `camss-csid.h`, and `camss-csid-gen3.h`.
- Uses common CSID helpers for format lookup, output-code selection, and lite detection.
- Requires CAMSS core support for `csid_wrapper_base` and `camss_buf_done()` integration.

## Integration Points

- Selected through CAMSS resource data as `csid_ops_gen3`.
- VFE/IFE integration is tighter than older generations because CSID owns buffer-done handling and wrapper routing.
- Register-update callbacks are exposed through `struct csid_hw_ops.reg_update` for other subdevices.

## Risks

- Offset selection depends on both lite status and SoC version; wrong resource data can silently program invalid registers.
- Buffer-done IRQ offset differs across lite/full and 690/non-690 paths.
- Gen3 disables testgen, so userspace expecting CSID test patterns will not see a test-pattern menu.

## Test/Build Signals

- Build should compile `camss-csid-gen3.o` and resolve gen3 operation-table symbols.
- Runtime tests should cover reset completion, wrapper routing, RDI enable/disable, register-update IRQ clearing, buffer-done callbacks, and SoC-version offset variants.
