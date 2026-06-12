# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7615/soc.c

## Purpose
`soc.c` adds MT7622 WMAC platform-device support for the MT7615 driver. It locates MT7622-specific infrastructure control state, maps platform MMIO resources, and connects platform probe/remove to the common MT7615 MMIO registration and teardown paths.

## Important APIs/Data Structures
- `mt7622_wmac_init()` resolves the `mediatek,infracfg` syscon phandle for MT7622 devices.
- `mt7622_wmac_probe()` obtains IRQ and MMIO resource 0, then calls `mt7615_mmio_probe()` with `mt7615e_reg_map`.
- `mt7622_wmac_remove()` calls `mt7615_unregister_device()`.
- `mt7622_wmac_of_match[]` matches `mediatek,mt7622-wmac`.
- `struct platform_driver mt7622_wmac_driver` is registered by `mmio.c` when `CONFIG_MT7622_WMAC` is enabled.

## Control Flow
During common registration, `mt7615_register_device()` calls `mt7622_wmac_init()`. Non-MT7622 devices return immediately. MT7622 devices look up `infracfg` and fail registration if it is missing. Platform probe gets the IRQ and maps IO memory, then delegates the rest of initialization to the common MMIO probe.

## Dependencies
- Includes Linux platform, regmap, syscon, and OF APIs plus `mt7615.h`.
- Depends on chip detection through `is_mt7622()` and common MMIO registration.
- Uses MT7622 firmware declarations from `mt7615.h`.

## Integration Points
- `mmio.c` registers/unregisters `mt7622_wmac_driver`.
- `mt7622_trigger_hif_int()` is declared in `mt7615.h` and used by reset code; this file ensures `dev->infracfg` exists for MT7622.
- Device tree must provide the compatible string and `mediatek,infracfg` phandle.

## Risks
- Missing or incorrect `mediatek,infracfg` phandle prevents MT7622 registration.
- Platform remove assumes driver data resolves to `struct mt7615_dev *`; common probe/driver-data setup must be correct.
- MT7622 shares `mt7615e_reg_map`; hardware differences outside that map need handling elsewhere.

## Test/Build Signals
- Build with `CONFIG_MT7622_WMAC` enabled should compile this platform driver and firmware declarations.
- Device-tree boot should bind `mediatek,mt7622-wmac`, map resources, log ASIC revision through `mmio.c`, and register the wireless device.
- Reset tests on MT7622 should verify HIF interrupt triggering through infracfg.
