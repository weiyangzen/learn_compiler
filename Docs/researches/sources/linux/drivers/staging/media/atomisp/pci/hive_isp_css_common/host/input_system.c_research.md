# Research: sources/linux/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/input_system.c

## Purpose
This file implements the 2400 input-system host configuration path: CSI receiver port controls, input selector/switch programming, input-buffer partitioning, and commit-time register programming for sensor channels.

## Important APIs/data structures
functions `receiver_set_compression`, `receiver_port_enable`, `is_receiver_port_enabled`, `receiver_irq_enable`, `receiver_get_irq_info`, `receiver_irq_clear`, `receiver_rst`, `gp_device_rst`, and 23 more; types `mipi_port_id`; macros/register constants `ZERO`, `ONE`; file-scope data `IB_BUFFER_NULL`, `config`

## Control flow
The path starts with `input_system_configuration_reset()`, which disables receiver ports and resets the input network, GP device, and switch while clearing the static `config`. Channel helpers such as `input_system_csi_fifo_channel_cfg()`, `input_system_csi_sram_channel_cfg()`, and `input_system_csi_xmem_channel_cfg()` stage `channel_cfg_t` values through `input_system_configure_channel()` and `input_system_configure_channel_sensor()`. `input_system_configuration_commit()` then allocates input-buffer regions in `input_buffer_configuration()` and calls `configuration_to_registers()` to program multicast, mux, capture/acquisition/controller units, selector, and switch registers.

## Dependencies
includes `"system_global.h"`, `"input_system.h"`, `<type_support.h>`, `"gp_device.h"`, `"assert_support.h"`, `"input_system_private.h"`; `assert_support.h` validation; GP-device register access; SP control/DMEM definitions.

## Integration points
Called through the `input_system` public interface included by higher-level AtomISP CSS code. Integrates with CSI receiver, GP device input selector/switch, and input-system network programming. Feeds interrupt enable/status paths used by SP, ISP, input formatter, input system, and GP-device IRQ domains.

## Risks
The file uses one static `config` object, so callers must reset and commit in a disciplined order and cannot safely build independent configurations concurrently. Several modes are stubbed or return `INPUT_SYSTEM_ERR_PARAMETER_NOT_SUPPORTED`, and comments note questionable soft-reset behavior and incomplete receiver programming. Buffer sizing is arithmetic on word counts, making overflow or inconsistent shared acquisition-buffer dimensions important to test.

## Test/build signals
Build coverage comes from compiling the AtomISP staging driver and its CSS support objects with these headers visible. Useful runtime signals are successful camera pipeline bring-up, no assertion failures on block IDs/base addresses, correct MMIO traces for the named registers, clean IRQ/event handling, and stable stream capture or diagnostic state dumps for this block.
