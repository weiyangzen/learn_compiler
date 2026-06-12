# Research: sources/linux/drivers/gpu/drm/bridge/adv7511/adv7511_cec.c

## Purpose
`adv7511_cec.c` implements optional HDMI CEC support for ADV7511/ADV7533/ADV7535 bridges, including adapter initialization, enable/disable, logical address programming, transmit, receive, and IRQ processing.

## Important APIs/Data Structures
Public functions are `adv7511_cec_init()`, `adv7511_cec_enable()`, `adv7511_cec_log_addr()`, `adv7511_cec_transmit()`, and `adv7511_cec_irq_process()`. Static RX register arrays map the three hardware receive buffers. The code uses CEC core `struct cec_msg` and DRM HDMI CEC helper notifications.

## Control Flow
Initialization obtains/enables the CEC clock, stores connector, resets CEC logic, sets non-legacy RX buffering, and programs clock divider. Enable powers CEC, clears RX buffers, disables TX initially, and enables CEC IRQ bits. IRQ processing handles TX completion/error status and reads RX buffers in timestamp order. Logical address setup fills up to three hardware masks. Transmit writes frame bytes, length, retry count, clears stale IRQ status, and enables TX.

## Dependencies
It depends on Linux device/clock/module/slab headers, media CEC types, DRM HDMI CEC helper, and `adv7511.h`.

## Integration Points
`adv7511_drv.c` wires these functions into bridge HDMI CEC ops and calls `adv7511_cec_irq_process()` from the shared IRQ handler.

## Risks
Missing CEC I2C client returns `-EIO`. Clock acquisition failures are treated as nonfatal except probe deferral. Address capacity is limited to three logical addresses.

## Test/Build Signals
Build with `CONFIG_DRM_I2C_ADV7511_CEC=y`. Runtime signals include CEC adapter registration, logical address allocation, successful transmit callbacks, received messages in correct order, and IRQ status acknowledgement.
