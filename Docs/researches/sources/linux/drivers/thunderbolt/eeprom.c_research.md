# Research: sources/linux/drivers/thunderbolt/eeprom.c

## Purpose
`eeprom.c` reads and parses Thunderbolt/USB4 device ROM (DROM) data from multiple sources. It supports bit-banged EEPROM access for older devices, EFI-provided host DROM, DMA/NVM-backed host DROM, USB4 DROM reads, UID-only reads, checksum validation, entry parsing, and population of switch identity, names, vendor/device IDs, disabled ports, link numbers, and dual-link relationships.

## Important APIs/Data Structures
- EEPROM helpers manipulate `struct tb_eeprom_ctl` via `tb_eeprom_ctl_read/write()`, activate/deactivate bit banging, transfer bits, and read byte ranges.
- `struct tb_drom_header` describes UID CRC, UID, data CRC, revision, data length, and Thunderbolt v1 vendor/model fields.
- `struct tb_drom_entry_header`, `struct tb_drom_entry_generic`, `struct tb_drom_entry_port`, and `struct tb_drom_entry_desc` model DROM entries.
- Public APIs are `tb_drom_read_uid_only()` and `tb_drom_read()`.
- Private copy paths include `tb_drom_copy_efi()`, `tb_drom_copy_nvm()`, `usb4_copy_drom()`, and `tb_drom_bit_bang()`.

## Control Flow
UID-only reads fetch the first nine DROM bytes through EEPROM bit banging, validate CRC8 over the UID, and return the UID. Full reads are skipped if `sw->drom` already exists. Host-router reads prefer USB4 DROM access on USB4 switches; non-USB4 host routers try EFI property `ThunderboltDROM`, then DMA/NVM flash read, then UID-only fallback. Device-router reads use USB4 DROM access for USB4 switches or bit-banged EEPROM for older switches.

Copy helpers allocate `sw->drom`, set the debugfs blob metadata when debugfs is enabled, and read the full DROM. Parsing checks that the DROM size matches `data_len + TB_DROM_DATA_START`, selects USB4 revision 3 parsing or legacy v1 parsing, verifies UID CRC for v1, warns but continues on data CRC32 mismatch, then iterates variable-length entries. Generic entries fill vendor/device names and USB4 product descriptor IDs; port entries mark disabled ports and configure link/dual-link metadata for lane ports.

## Dependencies
The file depends on Thunderbolt switch/port helpers from `tb.h`, config-space access through `tb_sw_read/write()` and `tb_port_read()`, Linux CRC32C, firmware/device properties, DMA mailbox access from `dma_port.c`, USB4 DROM helpers, and debugfs blob fields under `CONFIG_DEBUG_FS`.

## Integration Points
Switch enumeration calls `tb_drom_read()` to enrich `struct tb_switch` with stable identity and port metadata. Debugfs exposes `sw->drom_blob` as a DROM blob when present. DMA mailbox code supplies host DROM reads from NVM. USB4 switch helpers supply USB4 DROM/UID reads. Resume code can use `tb_drom_read_uid_only()` to compare live device identity without relying on cached DROM data.

## Risks
- `tb_eeprom_read_n()` does not call `tb_eeprom_active(sw, false)` on all intermediate error paths after activation, so a failed bit-bang transfer can leave ROM access enabled until higher-level recovery.
- DROM data CRC mismatches are warnings only; parsing continues, so corrupted but structurally plausible DROM data can affect names or port metadata.
- Variable-length entry parsing protects against overrun and zero length, but malformed entry contents can still produce partial switch metadata before failure.
- Host DROM source fallback means behavior differs by platform: EFI, DMA/NVM, USB4, and raw EEPROM paths expose different failure modes and identity semantics.
- `tb_drom_copy_nvm()` reads UID separately because NVM DROM UID may be a placeholder; failure of that UID read is ignored.

## Test/Build Signals
Build signals include successful compilation with CRC, property, debugfs, DMA mailbox, and USB4 helper declarations. Runtime signals include successful switch DROM reads during enumeration, valid UID CRC, expected vendor/device/name population, correct disabled/dual-link port metadata, DROM blob visibility in debugfs, and warnings for CRC/size/version anomalies without kernel crashes.
