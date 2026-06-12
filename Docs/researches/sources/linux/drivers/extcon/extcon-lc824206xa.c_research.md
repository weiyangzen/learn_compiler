# Research: sources/linux/drivers/extcon/extcon-lc824206xa.c

## Purpose
This I2C driver supports the ON Semiconductor LC824206XA micro-USB switch/accessory detector. It detects USB host/device/charger/ACA/fast-charge states, controls a switch matrix and VBUS boost regulator, and exposes charger information through power_supply.

## Important APIs and Data Structures
`struct lc824206xa_data` stores the work item, I2C client, extcon device, power_supply, VBUS regulator, USB type, current and previous cable, switch-control state, VBUS status, boost state, and fast-charge board property. The driver supports extcon states for USB host, SDP/CDP/DCP/ACA, and fast charging.

## Control Flow
Probe allocates state, reads the optional `onnn,enable-miclr-for-dcp` property, gets the VBUS regulator, initializes undocumented chip registers, clears/masks interrupts, enables ID ADC auto mode and charger detection, registers extcon and power_supply, requests the IRQ, and schedules initial work. IRQ handling reads and clears interrupt bits, then schedules work.

`lc824206xa_work()` reads status, resolves ambiguous ID states through a temporary continuous ADC conversion, handles out-of-spec OTG charging hubs, detects charger type, updates VBUS boost, writes switch-control changes, updates extcon cable state, and notifies the power_supply.

## Dependencies
The driver depends on I2C SMBus byte access, extcon provider APIs, power_supply, regulators, workqueues, interrupts, and firmware device properties.

## Integration Points
It binds to I2C ID `lc824206xa`, exports extcon connector states, controls a `vbus` regulator, and registers a USB-type power_supply named `lc824206xa-charger-detect`.

## Risks
The source comments state that register definitions are based on reverse-engineered/Android-source information rather than a full public datasheet. Interrupt clear bits must be written then reset to zero; missing that sequence can wedge interrupts. Fast-charge-over-mic routing is board-specific and can misroute analog lines if the property is wrong.

## Test and Build Signals
Build requires I2C, extcon, regulators, and power_supply. Runtime signals include successful register initialization, IRQ-driven work execution, switch register updates, VBUS regulator state changes in host mode, extcon transitions, and power_supply property updates for online/type/current max.
