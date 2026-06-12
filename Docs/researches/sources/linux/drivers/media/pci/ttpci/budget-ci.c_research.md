# Research: sources/linux/drivers/media/pci/ttpci/budget-ci.c

## Purpose
This file implements the `budget-ci` SAA7146 budget DVB driver variant for cards with a CI connector and no analog video input. It initializes the common budget core, MSP430-based infrared remote input, DVB CA EN50221 CI support, board-specific frontends/tuners, IRQ work handling, and PCI extension registration.

## Important APIs and Data Structures
`struct budget_ci` wraps `struct budget` with CI bottom-half work, slot state, CI IRQ capability, a `dvb_ca_en50221` instance, infrared state, and a tuner PLL address.

`struct budget_ci_ir` owns the `rc_dev`, MSP430 work item, device naming strings, RC5 address filter, decoded command state, and full-RC5 mode flag.

CI register access uses DEBI address spaces: `DEBIADDR_CICONTROL`, `DEBIADDR_CIVERSION`, `DEBIADDR_IO`, and `DEBIADDR_ATTR`, with `DEBICICTL` and `DEBICICAM` as DEBI control bases.

Frontend support is selected in `frontend_init()` by subsystem device ID, attaching combinations including STV0299/ALPS, STV0297, TDA10045/46, STV0288/STB6000, TDA10023/TDA827x, STB0899/STB6100, and LNBP21.

## Control Flow
`budget_ci_attach()` allocates state, initializes the common budget core, registers the MSP430 IR device, initializes CI if detected, assigns DVB adapter private data, attaches/registers the frontend, and installs budget hooks.

The IR path enables GPIO IRQs, queues `msp430_ir_interrupt()` on MASK_06, reads command/device bytes from DEBI, reconstructs RC5-like events, applies optional device filtering, and reports keys through rc-core.

`ciintf_init()` enables DEBI pins, verifies CI firmware version, determines initial CAM presence, chooses IRQ or polling mode depending on firmware version `0xa2`, registers CA callbacks, configures GPIO IRQs when supported, enables the interface, and sends an initial synthetic CAM-change notification.

CI IRQ work reads CAM status, switches GPIO trigger polarity, and reports insertion, removal, ready, or FR/DA events to DVB CA. Polling provides the same present/ready state when IRQs are unavailable or as a fallback.

`budget_ci_irq()` queues IR work for MASK_06, delegates transport IRQs on MASK_10, and queues CI work on MASK_03 when CI IRQ support is active. Detach releases CI, IR, frontend, budget core, disables frontend/CI GPIO, and frees state.

## Dependencies
The file depends on `budget.h`, SAA7146 IRQ/GPIO helpers, DVB CA EN50221, rc-core, workqueues, I2C, and a broad set of DVB frontend/tuner/LNB helper headers. Kconfig requires `RC_CORE` for this driver.

## Integration Points
The driver registers as an SAA7146 extension named `budget_ci dvb`. The common budget core supplies DVB adapter, I2C adapter, DEBI helpers, IRQ10 handling, and TS port switching. rc-core exposes the IR receiver, and DVB CA exposes the CI slot. Frontend attach code provides the DVB tuning surface.

## Risks
MSP430 IR byte ordering can lose command/device pairing; the code intentionally drops incomplete pairs. CI firmware `0xa2` lacks interrupts, so behavior differs between polling and IRQ-capable boards. GPIO trigger polarity changes are state-dependent and can miss or duplicate CAM events if slot state drifts. Frontend selection is tied to subsystem IDs and contains board-specific reset delays and attach cleanup paths. `msp430_ir_deinit()` calls both `rc_unregister_device()` and `rc_free_device()` on the stored device, which should be reviewed against rc-core ownership expectations for the kernel version being targeted.

## Test and Build Signals
Build coverage requires `CONFIG_DVB_BUDGET_CI`, `RC_CORE`, and selected frontend/tuner helpers. Runtime signals include registered DVB adapter/frontend for each supported subsystem ID, rc-core input device with the expected keymap, CAM present/ready events through DVB CA, correct operation on both IRQ and non-IRQ CI firmware, transport IRQ handling on MASK_10, and clean detach with no pending work.
