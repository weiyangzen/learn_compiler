# Research: sources/linux/drivers/mfd/wm8350-core.c

## Purpose
This is the WM8350-family MFD core. It wraps regmap register access, provides hardware lock/unlock helpers, implements AUXADC reads, validates WM8350/WM8351/WM8352 chip identity and revision, initializes IRQ support, invokes platform initialization, and registers the core child platform devices.

## Important APIs/data structures
Exported APIs include `wm8350_clear_bits()`, `wm8350_set_bits()`, `wm8350_reg_read()`, `wm8350_reg_write()`, `wm8350_block_read()`, `wm8350_block_write()`, `wm8350_reg_lock()`, `wm8350_reg_unlock()`, `wm8350_read_auxadc()`, and `wm8350_device_init()`. `reg_lock_mutex` serializes writes to the hardware security register and updates `wm8350->unlocked`. `wm8350_read_auxadc()` uses `wm8350->auxadc_mutex` and `wm8350->auxadc_done`. `wm8350_client_dev_register()` creates child platform devices for codec, GPIO, hwmon, power, RTC, and watchdog.

## Control flow
Bus probe code allocates `struct wm8350`, creates a regmap, and calls `wm8350_device_init()`. The core reads reset ID, ID, and revision registers, rejects non-WM8350 IDs, rejects unsupported customer IDs, maps mask/chip revision to WM8350/WM8351/WM8352 capabilities, and initializes AUXADC synchronization primitives. It then initializes IRQs, optionally requests the nested AUXADC data-ready IRQ, invokes platform `init`, unmasks system interrupts, and registers each child platform device. AUXADC reads enable the ADC, optionally configure scale/reference for AUX1-AUX4, trigger polling, wait briefly for completion, read back the result if the poll bit cleared, disable the ADC, and return masked sample data.

## Dependencies
The file depends on Linux regmap, platform devices, interrupt handling, completions, mutexes, and WM8350 headers for audio, comparator, GPIO, PMIC, RTC, supply, and watchdog definitions. It calls `wm8350_irq_init()` and `wm8350_irq_exit()` from the IRQ sibling file and relies on the bus wrapper to provide a regmap.

## Integration points
This core is called by the WM8350 I2C front end. The child platform devices it creates are the integration surface for the codec, GPIO, hwmon, power/supply, RTC, and watchdog drivers. The exported register helpers are shared by those child drivers, while the AUXADC helper is used by monitoring and power code that needs analog readings.

## Risks
`wm8350_reg_read()` returns an unsigned 16-bit value even after logging a regmap read error, so callers cannot reliably distinguish a failed read from register value zero without using regmap directly. Child device registration is nonfatal, so partial systems can boot with missing children. `wm8350_client_dev_register()` contains a duplicated `platform_device_alloc()` assignment, which leaks the first allocation if preserved exactly by this source version. AUXADC timeout logs an error but still returns the initialized result value masked to data bits, which may be zero. Revision gating intentionally refuses unknown hardware for safety.

## Test/build signals
Build coverage requires WM8350 core, regmap, platform device, and IRQ support. Runtime signals include ID/revision logs, successful platform `init`, successful IRQ setup when an IRQ is supplied, successful AUXADC IRQ request when nested IRQs exist, and child platform devices appearing under the parent. Failure signals include unsupported CUST_ID, unknown mask/chip revision, AUXADC timeout, child allocation failures, or IRQ request errors.
