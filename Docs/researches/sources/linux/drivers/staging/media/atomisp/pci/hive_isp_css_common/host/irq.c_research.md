# Research: sources/linux/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/irq.c

## Purpose
This host implementation file provides the C-side operations for the AtomISP CSS IRQ controller block, using the public/local/private headers to validate IDs and access hardware registers.

## Important APIs/data structures
functions `irq_clear_all`, `irq_enable_channel`, `irq_enable_pulse`, `irq_disable_channel`, `irq_get_channel_id`, `irq_raise`, `any_virq_signal`, `cnd_virq_enable_channel`, and 7 more; types `virq_id`, `hrt_isp_css_irq_status`, `virq_info`; macros/register constants `__INLINE_GP_DEVICE__`

## Control flow
Public IRQ operations validate IDs, map logical controller/channel offsets, read-modify-write enable or status registers, and then wait for posted writes where required. Virtual IRQ helpers translate nested IRQ domains through `virq_get_irq_id()`, gather first pending channel into `struct virq_info`, and clear or conditionally enable all underlying hardware channels.

## Dependencies
includes `"assert_support.h"`, `"irq.h"`, `"gp_device.h"`, `"irq_private.h"`; `assert_support.h` validation; GP-device register access; SP control/DMEM definitions.

## Integration points
Called through the `irq` public interface included by higher-level AtomISP CSS code. Feeds interrupt enable/status paths used by SP, ISP, input formatter, input system, and GP-device IRQ domains.

## Risks
Wrong channel counts or offset tables can misroute virtual IRQs. The write-completion loop assumes the target register eventually reflects the write, so invalid base addresses or stalled hardware can hang low-level flows.

## Test/build signals
Build coverage comes from compiling the AtomISP staging driver and its CSS support objects with these headers visible. Useful runtime signals are successful camera pipeline bring-up, no assertion failures on block IDs/base addresses, correct MMIO traces for the named registers, clean IRQ/event handling, and stable stream capture or diagnostic state dumps for this block.
