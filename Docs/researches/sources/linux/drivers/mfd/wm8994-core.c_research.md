# Research: sources/linux/drivers/mfd/wm8994-core.c

## Purpose
This file is the I2C-facing MFD core for the Wolfson WM8994 codec family, covering WM8994, WM8958, and WM1811 devices. It identifies the attached chip, selects the right regmap cache description, applies revision patches, manages regulators and runtime power, initializes IRQ support, and registers child devices for codec, GPIO, and on-chip LDO functions.

## Important APIs/Data Structures
- `wm8994_i2c_driver` exposes the kernel I2C driver with OF and legacy I2C IDs.
- `wm8994_device_init()` and `wm8994_device_exit()` own the common bring-up and teardown sequence after the bus regmap is available.
- `wm8994_suspend()` and `wm8994_resume()` implement runtime PM around regulator control and regcache synchronization.
- `wm8994_regulator_devs` registers two `wm8994-ldo` cells before main supply acquisition, while `wm8994_devs` registers `wm8994-codec` and `wm8994-gpio`.
- Supply-name arrays differ by chip family: `wm1811_main_supplies`, `wm8994_main_supplies`, and `wm8958_main_supplies`.
- Revision patch arrays `wm8994_revc_patch`, `wm8958_reva_patch`, and `wm1811_reva_patch` are installed with `regmap_register_patch()`.

## Control Flow
Probe allocates `struct wm8994`, stores it as I2C client data, records the IRQ, derives the device type from the match table, creates a minimal 16-bit I2C regmap, and calls `wm8994_device_init()`. Initialization copies platform data if present, overlays supported OF properties, registers LDO children first, chooses the supply list by device type, gets and enables regulators, reads the software-reset register as the chip ID, reads the revision register, chooses any required patch and final regmap configuration, reinitializes the regcache, resets the hardware, applies GPIO defaults and pull configuration, initializes the IRQ chip, adds codec/GPIO child devices, and enables runtime PM. Exit reverses the active pieces by synchronizing runtime PM, removing IRQ support, disabling/freeing regulators, and removing MFD children.

## Dependencies
- Kernel MFD, I2C, OF, runtime PM, regulator, regmap, slab, delay, and module infrastructure.
- Public WM8994 headers provide `struct wm8994`, platform data, register definitions, IRQ numbers, and helper calls such as `wm8994_reg_read()`, `wm8994_reg_write()`, and `wm8994_set_bits()`.
- Local `"wm8994.h"` provides the exported regmap config declarations selected during initialization.
- `wm8994_irq_init()` and `wm8994_irq_exit()` are implemented in the sibling IRQ file.

## Integration Points
- Device-tree compatibles `wlf,wm1811`, `wlf,wm8994`, and `wlf,wm8958` select the initial chip type; legacy I2C IDs provide the same mapping.
- OF properties such as `wlf,gpio-cfg`, `wlf,micbias-cfg`, lineout mode flags, speaker mode pull-up, and chip-select pull-down feed platform data.
- Child drivers bind through MFD cell names `wm8994-ldo`, `wm8994-codec`, and `wm8994-gpio`.
- The codec and GPIO children consume IRQ resources from the nested regmap IRQ domain.

## Risks
- LDO child devices must be added before the parent tries to acquire supplies, because some supplies may be provided by those children.
- The file intentionally avoids devres for regulator bulk get/free because child-provided regulators are removed before the parent devres cleanup would run.
- Runtime suspend can be skipped for WM8958/WM1811 when microphone detect remains active, so callers must not assume every suspend request powers the hardware down.
- Revision handling changes WM1811 revision numbering and applies silicon-specific patches; incorrect type or revision detection can corrupt register cache behavior.
- `wm8994_irq_init()` return is not checked in this file, so IRQ registration failure may not stop child registration.

## Test/Build Signals
- Build signals include successful compilation of the I2C driver and resolution of exported regmap configs and IRQ helpers.
- Probe logs should report chip name, revision letter, and `CUST_ID`.
- Useful runtime checks are regulator acquisition/enabling, ID register read, regcache reinitialization, patch registration, MFD child creation, and runtime suspend/resume cache sync messages.
