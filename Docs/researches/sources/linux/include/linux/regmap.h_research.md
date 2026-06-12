# Research: sources/linux/include/linux/regmap.h

## Purpose
This header declares the Linux register map framework API. Regmap abstracts register I/O across buses, adds optional caching, locking, endianness formatting, bulk and async access, bitfield helpers, paged ranges, and generic IRQ-chip support.

## Important APIs/Data Structures
Core structures include `struct regmap_config`, `struct regmap_bus`, `struct reg_default`, `struct reg_sequence`, `struct regmap_range`, `struct regmap_access_table`, `struct regmap_range_cfg`, `struct reg_field`, `struct regmap_irq`, and `struct regmap_irq_chip`. API families cover `regmap_init*()` and `devm_regmap_init*()` for I2C, SPI, MMIO, SPMI, SoundWire, I3C, FSI, AC97, MDIO, and generic buses; register reads/writes; raw, bulk, no-increment, multi-register, async, and update-bits operations; regcache control; field allocation/read/update; and regmap IRQ chip registration.

## Control Flow
Drivers describe bus formatting, access permissions, cache policy, locking, and optional register windows in `regmap_config`, then create a regmap using a bus-specific init macro. I/O helpers validate access, handle locking, format register/value bytes, optionally hit cache paths, and call bus callbacks. Update-bits helpers centralize read/modify/write logic. Poll macros repeatedly read a register or field until a condition or timeout. IRQ-chip registration maps register status/mask/ack/type fields into Linux IRQ domains.

## Dependencies
The header depends on device model types, many bus forward declarations, bit operations, delay and polling helpers, lockdep keys, IRQ domains, firmware nodes, cache types, endianness definitions, and optional `CONFIG_REGMAP` behavior. When regmap is disabled, many APIs become stubs returning `-EINVAL` or `-ENOTSUPP`.

## Integration Points
Regmap is a major integration layer for PMICs, audio codecs, regulators, MFDs, GPIO/IRQ controllers, and bus drivers. Regulator helpers in this work item use regmap for voltage selector, enable, bypass, ramp, current-limit, and active-discharge registers.

## Risks
Incorrect `reg_bits`, `val_bits`, stride, shift, endianness, or access-table configuration can silently address the wrong hardware registers. Cache-only and cache-bypass modes must be sequenced carefully around suspend/resume. Generic IRQ chips require correct mask/ack polarity and status semantics to avoid lost or stuck interrupts.

## Test/Build Signals
Build signals include `CONFIG_REGMAP` enabled and disabled builds plus bus-specific init users. Runtime signals include register read/write smoke tests, regcache sync after suspend, polling timeout behavior, async completion, field update correctness, and IRQ masking/acknowledgement tests.
