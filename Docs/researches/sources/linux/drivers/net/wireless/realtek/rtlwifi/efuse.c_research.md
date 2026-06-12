# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/efuse.c

## Purpose
`efuse.c` implements low-level EFUSE access, EFUSE logical-map reconstruction, shadow-map update/programming, EFUSE power control, EEPROM-derived hardware information extraction, and firmware block/page writes. It is shared by rtlwifi chip drivers through `rtl_efuse_ops_init()`.

## Important APIs/Data Structures
- `static const struct rtl_efuse_ops efuse_ops` exposes one-byte and logical-map reads.
- Physical access APIs include `efuse_initialize()`, `efuse_read_1byte()`, `efuse_write_1byte()`, `read_efuse_byte()`, and `efuse_one_byte_read()`.
- Logical-map APIs include `read_efuse()`, `efuse_shadow_read()`, `efuse_shadow_write()`, `rtl_efuse_shadow_map_update()`, `efuse_shadow_update_chk()`, and `efuse_shadow_update()`.
- Programming internals use `struct pgpkt_struct`, word-enable masks, `efuse_pg_packet_read()`, `efuse_pg_packet_write()`, and `enable_efuse_data_write()`.
- Firmware helpers include `rtl_fw_block_write()`, `rtl_fw_page_write()`, and `rtl_fill_dummy()`.
- `rtl_get_hwinfo()` validates EEPROM ID, copies VID/DID/SVID/SMID, device address, channel plan, EEPROM version, OEM ID, and tx-power source flags.

## Control Flow
Physical reads program EFUSE address bits into `EFUSE_CTRL`, trigger a read, poll completion, and return the data byte or `0xff` on failure/out-of-range. `read_efuse()` walks raw EFUSE packet headers, including extended headers, reconstructs 4 word units per section into a temporary logical table, copies the requested range, and updates used-byte/usage statistics through hardware registers.

Shadow updates compare `EFUSE_INIT_MAP` and `EFUSE_MODIFY_MAP`, estimate required capacity, power EFUSE for writes, write changed sections with word-enable masks, power off, reread all map data, and synchronize modify back to init. Packet programming scans existing packets, reuses matching empty slots where possible, writes headers/data, verifies written bytes, and recursively reprograms failed words within a repeat threshold.

Firmware writes set page bits in `REG_MCUFWDL`, then write data byte-by-byte for PCI or in 64/8/1-byte chunks for USB.

## Dependencies
The file depends on `wifi.h`, `efuse.h`, `pci.h`, low-level `rtl_read_*`/`rtl_write_*` accessors, hardware maps in `rtlpriv->cfg->maps`, chip type values in `rtlhal->hw_type`, and PCI-private state for `rtl_get_hwinfo()`.

## Integration Points
- Probe initializes `rtlpriv->efuse.efuse_ops` through `rtl_efuse_ops_init()`.
- Hardware-specific `read_eeprom_info()` and initialization routines consume `rtl_get_hwinfo()` and shadow-map APIs.
- Firmware loaders use block/page write helpers after firmware bytes have been staged by `core.c`.
- Power-management and initialization code call `efuse_power_switch()` before raw map reads/writes.

## Risks
- EFUSE is one-time programmable; write paths are capacity-sensitive and irreversible.
- Several allocation paths in `read_efuse()` use `GFP_ATOMIC` and can partially allocate nested arrays; cleanup handles common cases but memory pressure still prevents map reconstruction.
- Packet write uses a static `repeat_times`, which may retain state across calls and complicate error recovery.
- Some functions return `int` but use boolean semantics.
- `rtl_get_hwinfo()` is PCI-specific because it obtains a PCI device from `rtl_pcipriv()`.

## Test/Build Signals
- Successful probe should read EFUSE, validate EEPROM ID, populate the device MAC address, and set channel plan data.
- Debug builds can dump EFUSE maps via `RT_PRINT_DATA()`.
- Firmware download paths are validated by later hardware initialization and firmware ready status, not by this file alone.
