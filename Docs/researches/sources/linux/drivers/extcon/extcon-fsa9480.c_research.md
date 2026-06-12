# Research: sources/linux/drivers/extcon/extcon-fsa9480.c

## Purpose
This I2C driver supports Fairchild FSA9480-compatible micro-USB switch/accessory detector chips. It maps device type registers to extcon cable states and configures automatic switching and attach/detach interrupts.

## Important APIs and Data Structures
`struct fsa9480_usbsw` stores the device, regmap, extcon device, and current 16-bit cable bitmap. `fsa9480_extcon_cable[]` lists supported extcon states. `cable_types[]` maps hardware device-type bit positions to extcon bitmasks.

## Control Flow
Probe requires an IRQ, allocates/registers extcon, initializes an I2C regmap, sets ADC detect timing, configures automatic switching, unmasks attach/detach interrupts, requests a threaded IRQ, enables wakeup, and performs initial detection. The IRQ reads and clears interrupt registers, then calls `fsa9480_detect_dev()`, which reads DEV_T1/DEV_T2, clears detached cable states, sets newly attached states, and stores the bitmap.

## Dependencies
The driver depends on I2C, regmap I2C, IRQ handling, extcon provider APIs, and wakeup device management. It matches I2C ID `fsa9480` and OF compatibles `fcs,fsa9480`, `fcs,fsa880`, and `ti,tsu6111`.

## Integration Points
It exposes USB host, USB device, charger, audio/video, and jig states through extcon. It initializes at `subsys_initcall`, earlier than ordinary module init, so connector state can be available during broader subsystem startup.

## Risks
The `fsa9480_volatile_reg()` function marks `INT1_MASK` volatile rather than the interrupt status registers, which is unusual for regmap caching. The cable bitmap uses device-type bit positions that must stay within the `cable_types[]` table. Unknown device bits are ignored only if their table entries are zero.

## Test and Build Signals
Build requires `EXTCON_FSA9480`, I2C, IRQ domain, and regmap I2C. Runtime signals include successful regmap creation, IRQ registration, attach/detach interrupt handling, and extcon state changes matching DEV_T1/DEV_T2 register values.
