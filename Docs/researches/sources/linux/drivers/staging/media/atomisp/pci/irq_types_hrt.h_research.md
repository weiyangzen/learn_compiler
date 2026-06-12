# Research: sources/linux/drivers/staging/media/atomisp/pci/irq_types_hrt.h

## Purpose
This header defines HRT CSS IRQ identifiers and IRQ status values used by low-level interrupt code.

## Important APIs/Data Structures
`enum hrt_isp_css_irq` enumerates software pins, CSI receivers, input formatters/selectors, input-system blocks, IF blocks, DMA, GP timer, GPIO, SP, ISP, GP device, and stream monitor IRQs. `enum hrt_isp_css_irq_status` defines `hrt_isp_css_irq_status_more_irqs` and `hrt_isp_css_irq_status_error`.

## Control Flow
There is no implementation. IRQ dispatch code maps hardware status bits or controller lines to these enum values and returns status enums while draining interrupts.

## Dependencies
The file is self-contained.

## Integration Points
CSS interrupt handling and platform glue use these enum names to route low-level IRQ events to input-system, SP, ISP, DMA, GPIO, and timer handlers.

## Risks
The enum is a hardware line namespace; reordering or inserting values can break array-indexed IRQ tables. The generic `error` status gives limited detail, so callers need additional logs for diagnosis.

## Test/Build Signals
Build validates enum names in handlers. Runtime signals include correct IRQ source decoding and no lost interrupts under sensor streaming.
