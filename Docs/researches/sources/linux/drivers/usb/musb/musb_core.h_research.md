# Research: sources/linux/drivers/usb/musb/musb_core.h

## Purpose
This header defines the shared MUSB core contract used by platform glue, host, gadget, DMA, debug, and core implementation files. It declares major controller state structures, platform operation callbacks, OTG/endpoint constants, helper wrappers, and exported core APIs.

## Important APIs and Data Structures
Key data structures are `struct musb_platform_ops`, `struct musb_hw_ep`, `struct musb_csr_regs`, `struct musb_context_registers`, and `struct musb`. Important helpers include `MUSB_HST_MODE()`, `MUSB_DEV_MODE()`, `is_host_active()`, `is_peripheral_active()`, `musb_read_fifosize()`, `musb_configure_ep0()`, `musb_platform_*()` wrappers, `musb_set_state()`, `musb_get_state()`, and `musb_otg_state_string()`. The platform ops quirk bits describe endpoint addressing, DMA type, session preservation, and platform-specific behavior.

## Control Flow
The header itself does not execute control flow, but it defines how runtime calls are routed. The core invokes optional platform callbacks through inline wrappers. Host/gadget code reads `struct musb` state and endpoint arrays. Platform glue supplies `struct musb_platform_ops` to customize initialization, interrupt clearing, FIFO access, DMA creation, mode forcing, VBUS, and recovery behavior.

## Dependencies
The header depends on Linux USB, gadget, HCD, OTG, PHY, timer, interrupt, device, list, and workqueue types. It also includes `musb_debug.h`, `musb_dma.h`, `musb_io.h`, `musb_gadget.h`, `musb_host.h`, and after defining `struct musb`, `musb_regs.h`.

## Integration Points
Every listed MUSB C file integrates through this header. Platform glue fills `struct musb_platform_ops`; `musb_core.c` owns lifecycle and interrupt dispatch; DMA backends use `struct musb_hw_ep` and `struct dma_channel`; debugfs reads `struct musb`; host/gadget paths use the endpoint request helpers and role state.

## Risks
`struct musb` centralizes many subsystems, so changes to field semantics can affect PM, IRQs, host scheduling, gadget behavior, and DMA. Platform ops are largely optional, making missing callbacks a runtime probe risk rather than a type error. Inline wrappers hide `NULL` callback handling, so callers must still know whether a no-op is acceptable.

## Test and Build Signals
Build signals include all MUSB platform, DMA, host, gadget, and debug sources compiling against this contract. Runtime signals include platform callbacks being called in the expected init/enable/disable/mode order, endpoint structures initialized for every configured endpoint, and OTG state reflected consistently in both `musb->xceiv->otg->state` and fallback `musb->otg_state`.
