# Research: sources/linux/drivers/bluetooth/btmrvl_sdio.h

## Purpose
Defines the SDIO-facing constants, buffer sizing rules, register-layout structs, and card/device descriptors used by the Marvell Bluetooth SDIO implementation.

## Important APIs/data structures
- Transfer sizing constants: `SDIO_HEADER_LEN`, `SDIO_BLOCK_SIZE`, `FIRMWARE_TRANSFER_NBLOCK`, `FW_EXTRA_LEN`, `MRVDRV_SIZE_OF_CMD_BUFFER`, and `ALLOC_BUF_SIZE`.
- Interrupt and state bit definitions: `HOST_POWER_UP`, `HOST_CMD53_FIN`, `HIM_DISABLE`, `HIM_ENABLE`, `UP_LD_HOST_INT_STATUS`, `DN_LD_HOST_INT_STATUS`, `DN_LD_CARD_RDY`, `CARD_IO_READY`, and `FIRMWARE_READY`.
- `struct btmrvl_plt_wake_cfg` carries platform wake IRQ state.
- `struct btmrvl_sdio_card_reg` captures chip-specific SDIO register offsets, including optional firmware-dump and read-to-clear fields.
- `struct btmrvl_sdio_card` is the transport runtime object holding the SDIO function, firmware names, register map, RX unit, Marvell private pointer, and optional DT wake configuration.
- `struct btmrvl_sdio_device` is the immutable per-device descriptor selected from the SDIO ID table.

## Control flow
- The header itself has no executable control flow, but it shapes the implementation’s major paths:
- `ALLOC_BUF_SIZE` determines the maximum receive allocation size for `btmrvl_sdio_card_to_host()`.
- `struct btmrvl_sdio_card_reg` drives all register reads/writes, allowing one code path to support several Marvell chip families.
- The host interrupt masks and card-ready bits define the handshake used by firmware download, TX completion, and RX servicing.
- Firmware-dump fields (`fw_dump_ctrl`, `fw_dump_start`, `fw_dump_end`) are optional; chips that leave them zero effectively disable the dump path.

## Dependencies
- Depends on Linux kernel types such as `u8`, `u16`, `u32`, `bool`, `struct sdio_func`, and `struct device_node`.
- Depends on Bluetooth limits like `HCI_MAX_FRAME_SIZE` for RX buffer sizing.
- Depends on `struct btmrvl_private`, which is declared elsewhere and plugged into the SDIO card object by the implementation.

## Integration points
- Consumed directly by `btmrvl_sdio.c`, which instantiates the register maps and per-device descriptors from these types.
- Forms the contract between the SDIO transport layer and the Marvell core by embedding `struct btmrvl_private *priv` in `struct btmrvl_sdio_card`.
- Encodes platform wake support via `struct btmrvl_plt_wake_cfg`, which is populated from DT in the implementation.

## Risks
- `ALLOC_BUF_SIZE` is derived from several firmware-facing constants; changing any of them without auditing packet-size assumptions can silently break RX.
- The register-layout struct uses optional fields rather than per-chip subclasses, so an incorrect table entry can route a working code path to the wrong register offsets.
- Several macros encode protocol assumptions in raw bitfields; those assumptions are not type-checked and are easy to misuse in the C file.

## Test/build signals
- Build signal: successful compilation requires the SDIO, Bluetooth, and Marvell transport types referenced by the structs and macros.
- Runtime signal: correct operation depends on the register-map values matching the selected hardware; mismatches would surface as firmware download failures, bad interrupt handling, or failed coredumps rather than compile-time errors.
