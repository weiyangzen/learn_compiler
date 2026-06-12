# Research: sources/linux/drivers/bluetooth/Kconfig

## Purpose
`drivers/bluetooth/Kconfig` defines the Linux Bluetooth transport-driver configuration matrix: top-level support libraries, transport-specific driver symbols, dependency rules, and feature-selection relationships for USB, UART, PCMCIA, SDIO, PCIe, and vendor helper modules.

## Important APIs/data structures
- Kconfig symbols rather than C APIs are the core interface here.
- Shared vendor/helper symbols:
  - `BT_INTEL`
  - `BT_BCM`
  - `BT_RTL`
  - `BT_QCA`
  - `BT_MTK`
- Driver symbols relevant to the scoped files:
  - `BT_HCIBCM203X`
  - `BT_HCIBPA10X`
  - `BT_HCIBFUSB`
  - `BT_HCIBT3C`
  - `BT_HCIBLUECARD`
  - `BT_ATH3K`
- Related transport prerequisites that affect those drivers:
  - `BT_HCIBTUSB`
  - `BT_HCIUART`
  - `BT_HCIUART_H4`

## Control flow
- Kconfig presents the `Bluetooth device drivers` menu only when `BT` is enabled.
- Selecting a driver symbol causes Kbuild to include the corresponding object from the Bluetooth Makefile.
- Dependency clauses prune availability:
  - USB transport drivers require `USB`.
  - PCMCIA card drivers require `PCMCIA && HAS_IOPORT`.
  - `BT_HCIBPA10X` additionally depends on `BT_HCIUART` and selects `BT_HCIUART_H4`, reflecting its use of H4 frame parsing despite being a USB transport.
  - `BT_ATH3K` depends on `BT_HCIBTUSB`, meaning the Atheros firmware-loader helper is only meaningful alongside the main USB HCI transport.
- `select` clauses pull in cross-cutting support:
  - `BT_HCIBCM203X`, `BT_HCIBFUSB`, `BT_HCIBT3C`, `BT_ATH3K`, and `BT_BCM` all select `FW_LOADER` where firmware loading is required.
  - `BT_HCIBTUSB_BCM` and `BT_HCIUART_BCM` select `BT_BCM`, wiring transport drivers to the shared Broadcom helper code in `btbcm.c`.

## Dependencies
- Depends on the global Bluetooth core symbol `BT`.
- Uses standard Kconfig relationships with `USB`, `PCMCIA`, `HAS_IOPORT`, `TTY`, `SERIAL_DEV_BUS`, `GPIOLIB`, `FW_LOADER`, and other transport prerequisites.
- The scoped entries indirectly depend on BlueZ HCI core support because they enable HCI transport drivers.

## Integration points
- Drives `drivers/bluetooth/Makefile` object inclusion through matching `CONFIG_*` symbols.
- Encodes firmware-loader requirements that match runtime `request_firmware()` usage in `ath3k.c`, `bcm203x.c`, `bfusb.c`, and `bt3c_cs.c`.
- Connects vendor-neutral transports to vendor helper modules, especially Broadcom support through `BT_BCM`.

## Risks
- Misdeclared dependencies can produce buildable but unusable combinations, or hide a needed helper module.
- `select` is powerful and bypasses reverse dependency checks; changes here can force in subsystems unexpectedly.
- The BPA10x dependency on `BT_HCIUART` is non-obvious and reflects parser reuse; removing it casually would break that driver’s H4 integration.

## Test/build signals
- Build-time signal is whether the associated `CONFIG_*` symbol becomes visible/selectable and emits the expected object in Kbuild.
- Help text documents intended hardware classes and expected module names (`bcm203x`, `bpa10x`, `bfusb`, `bt3c_cs`, `bluecard_cs`, `ath3k`).
- Firmware-related entries selecting `FW_LOADER` are a strong signal that runtime operation depends on firmware assets being installed.
