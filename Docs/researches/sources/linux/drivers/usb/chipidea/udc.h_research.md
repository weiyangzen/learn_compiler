# Research: sources/linux/drivers/usb/chipidea/udc.h

## Purpose
This header defines the ChipIdea UDC-specific DMA descriptor layouts, request wrappers, endpoint direction constants, and gadget-role entry points used by `udc.c`.

## Important APIs/Data Structures
- `CTRL_PAYLOAD_MAX` fixes EP0 control payload size at 64 bytes.
- `RX` and `TX` are direction indexes used throughout the ChipIdea endpoint arrays.
- `struct ci_hw_td` models the hardware transfer descriptor with `next`, `token`, and five page pointers.
- Transfer descriptor bit definitions include `TD_TERMINATE`, `TD_STATUS_ACTIVE`, `TD_STATUS_HALTED`, `TD_IOC`, `TD_TOTAL_BYTES`, and page-address masks.
- `struct ci_hw_qh` models the queue head with endpoint capability bits, current dTD pointer, overlay dTD, reserved word, and setup packet storage.
- Queue-head bit definitions include `QH_IOS`, `QH_MAX_PKT`, `QH_ZLT`, and `QH_MULT`.
- `struct td_node` links a DMA-allocated dTD into software lists and tracks remaining capacity for scatter-gather packing.
- `struct ci_hw_req` wraps `struct usb_request` with endpoint queue linkage, TD list linkage, and an `sg_table` used when bounce-buffering scatterlists.
- `ci_hdrc_gadget_init()` and `ci_hdrc_gadget_destroy()` are declared when `CONFIG_USB_CHIPIDEA_UDC` is enabled and stubbed otherwise.

## Control Flow
There is no runtime control flow in this header. Its layout and bit definitions are consumed by `udc.c` when allocating queue heads, building dTD chains, interpreting completion status, and exposing gadget-role initialization to the rest of the ChipIdea core.

## Dependencies
- Includes `linux/list.h` for software list linkage.
- Relies on USB request/control-request types from headers included by consumers.
- The enabled declarations require `struct ci_hdrc`, which is defined by the ChipIdea core headers included before or alongside this header.
- The fallback stubs depend on `-ENXIO` being available from kernel errno definitions included by users.

## Integration Points
- Provides the hardware/software contract between the UDC implementation and ChipIdea DMA engine.
- Lets the ChipIdea core call gadget initialization and destruction conditionally based on `CONFIG_USB_CHIPIDEA_UDC`.
- Supplies shared constants used when mapping logical endpoint directions into the controller's RX/TX endpoint array.

## Risks
- `struct ci_hw_td` and `struct ci_hw_qh` are packed and aligned for DMA; field or alignment changes would break hardware interpretation.
- Bit masks are consumed with endian conversions in `udc.c`; incorrect masks can corrupt descriptor token programming or completion decoding.
- The `sg_table` in `struct ci_hw_req` is only meaningful during bounce handling, so lifecycle mistakes in users can leak or restore the wrong scatterlist.
- Stubbed gadget init returns `-ENXIO`, so callers must treat gadget role as unavailable when UDC support is not compiled.

## Test/Build Signals
- Compile coverage should include both `CONFIG_USB_CHIPIDEA_UDC=y/m` and disabled builds to verify real declarations and stubs.
- Runtime validation is indirect through `udc.c`: successful endpoint queue-head allocation, dTD programming, EP0 setup handling, and request completion show that the descriptor layout matches hardware expectations.
