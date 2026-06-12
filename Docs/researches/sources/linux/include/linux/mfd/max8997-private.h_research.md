# Research: sources/linux/include/linux/mfd/max8997-private.h

## Purpose
This private MAX8997/MAX8966 header defines register maps, MUIC/haptic/RTC offsets, IRQ source/group numbering, internal device state, GPIO masks, and low-level register helper prototypes used by the MAX8997 MFD core and child drivers.

## Important APIs/Data Structures
Important enums include `enum max8997_pmic_reg`, `enum max8997_muic_reg`, `enum max8997_haptic_reg`, `enum max8997_rtc_reg`, `enum max8997_irq_source`, `enum max8997_irq`, and `enum max8997_types`. `struct max8997_dev` is the shared core object, holding PMIC, RTC, haptic, and MUIC I2C clients, locks, IRQ domain state, IRQ mask caches, hibernation register dump storage, battery device pointer, and GPIO state. Exported helpers include IRQ init/resume and register read/write/bulk/update functions.

## Control Flow
The MFD core initializes `struct max8997_dev`, creates sub-client access for PMIC/RTC/haptic/MUIC address spaces, initializes IRQ masks by group, and exposes register helpers to children. IRQ flow reads source registers, maps group bits to `MAX8997_*IRQ_*` values, and uses `irq_domain` for Linux IRQ delivery.

## Dependencies
The header includes `<linux/i2c.h>`, `<linux/export.h>`, and `<linux/irqdomain.h>`. It depends on the public `struct max8997_platform_data` from `max8997.h` and standard kernel mutex, platform-device, and I2C types included by users.

## Integration Points
PMIC regulator and charger code use the PMIC register map. MUIC/extcon code uses status and switch macros such as `CONTROL1_SW_USB`. Haptic code uses the haptic register enum. RTC code uses `MAX8997_RTC_*` offsets. GPIO support uses `MAX8997_NUM_GPIO` and GPIO interrupt/data masks.

## Risks
This header mixes several hardware address spaces; using a PMIC register constant with the MUIC or RTC client would be an integration bug. Some IRQ groups are marked ignored or not implemented, so consumers must not assume every enum source has a handler. The hibernation register dump size is derived from register-end constants, so changing register ranges can affect suspend/resume save storage.

## Test/Build Signals
Build signals are successful compilation of MAX8997 core, IRQ, regulator, MUIC, haptic, RTC, GPIO, and charger users. Runtime signals include correct IRQ-domain setup, stable suspend/resume register restore, working MUIC cable detection, and successful low-level read/update helper calls against each I2C sub-client.
