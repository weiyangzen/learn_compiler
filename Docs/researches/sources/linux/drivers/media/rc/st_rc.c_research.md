# Research: sources/linux/drivers/media/rc/st_rc.c

## Purpose
This platform driver supports the STMicroelectronics Comms IRB receiver block in either infrared or UHF receive mode. It converts hardware mark/total-symbol captures into rc-core raw pulse/space events.

## Important APIs/data structures
`struct st_rc_device` stores the device, IRQ and wake IRQ state, system clock, register bases, rc-core device, sampling adjustment fields, mode flag, and reset control. Register constants define the shared clock/sample registers and RX capture, interrupt, status, timeout, noise, and polarity registers.

Key functions include `st_rc_send_lirc_timeout`, `st_rc_rx_interrupt`, `st_rc_hardware_init`, `st_rc_open`, `st_rc_close`, `st_rc_probe`, `st_rc_remove`, and PM suspend/resume callbacks.

## Control flow
Probe requires an OF `rx-mode` property of `uhf` or `infrared`, obtains the clock, IRQ, I/O resource, and optional reset, initializes hardware, configures an `RC_DRIVER_IR_RAW` device, registers it, requests the IRQ, enables wakeup handling, and injects an initial timeout event for LIRC synchronization.

The IRQ handler drains the RX FIFO until empty, overrun, or a short loop timeout. It reads mark (`IRB_RX_ON`) and total symbol period (`IRB_RX_SYS`), treats `IRB_TIMEOUT` as the final symbol, subtracts mark from symbol to form the space duration, applies overclocking correction if needed, stores pulse and optional space events, or sends a timeout event for the last symbol.

## Dependencies
The driver depends on platform devices, OF matching, clocks, reset controls, MMIO, interrupts, rc-core raw events, pinctrl sleep/default states, and PM wake IRQ helpers.

## Integration points
It integrates with rc-core through raw event storage, open/close callbacks, and default `RC_MAP_EMPTY`. It integrates with device tree through `st,comms-irb` and the `rx-mode` property, and with system suspend through `device_init_wakeup`, `dev_pm_set_wake_irq`, and PM callbacks.

## Risks
Probe fails if `rx-mode` is absent or unsupported. Timing adjustment for non-exact base clocks uses integer math and may introduce drift. The IRQ loop uses a fixed 10 ms guard. Wake and non-wake suspend paths differ substantially, so resume must restore hardware only when it was powered down.

## Test/build signals
The file declares an OF match table and `module_platform_driver`. Tests should cover both `uhf` and `infrared` modes, overrun handling, final-symbol timeout injection, open/close interrupt gating, wake-enabled suspend, non-wake suspend with reset assertion, and resume with active users.
