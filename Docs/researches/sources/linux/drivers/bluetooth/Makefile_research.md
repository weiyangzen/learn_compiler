# Research: sources/linux/drivers/bluetooth/Makefile

## Purpose
`drivers/bluetooth/Makefile` maps Bluetooth Kconfig symbols to object files and composite module object lists, making it the build-system integration point for the scoped Bluetooth transport drivers and helper libraries.

## Important APIs/data structures
- Kbuild object assignments:
  - `obj-$(CONFIG_BT_HCIBCM203X) += bcm203x.o`
  - `obj-$(CONFIG_BT_HCIBPA10X) += bpa10x.o`
  - `obj-$(CONFIG_BT_HCIBFUSB) += bfusb.o`
  - `obj-$(CONFIG_BT_HCIBT3C) += bt3c_cs.o`
  - `obj-$(CONFIG_BT_HCIBLUECARD) += bluecard_cs.o`
  - `obj-$(CONFIG_BT_ATH3K) += ath3k.o`
  - `obj-$(CONFIG_BT_BCM) += btbcm.o`
- Composite object list of note:
  - `hci_uart-y` / `hci_uart-objs` with optional `hci_h4.o` inclusion through `CONFIG_BT_HCIUART_H4`.

## Control flow
- For each enabled `CONFIG_*` symbol, Kbuild appends the matching object file to the built-in archive or module link list.
- The file also assembles multi-object drivers such as `hci_uart`, where transport protocol objects are added conditionally.
- For the scoped files, the main implication is which source files become standalone modules versus helper libraries linked into other modules.

## Dependencies
- Consumes `CONFIG_*` symbols defined in `Kconfig`.
- Relies on the Linux Kbuild system’s `obj-*` convention.
- `bpa10x.c`’s runtime use of `hci_uart.h` aligns with Kconfig/Makefile configuration that can also build `hci_uart` and `hci_h4`.

## Integration points
- Direct bridge between configuration and compilation for the scoped source files.
- Ensures `btbcm.o` is built when Broadcom shared support is enabled, allowing other transport drivers to link against the exported helper symbols in `btbcm.c`.
- Reflects the separation between transport frontends (`ath3k.o`, `bcm203x.o`, `bfusb.o`, `bluecard_cs.o`, `bt3c_cs.o`, `bpa10x.o`) and reusable vendor logic (`btbcm.o`).

## Risks
- Incorrect symbol-to-object mapping would silently build the wrong module set.
- Helper modules like `btbcm.o` must remain keyed to shared feature symbols rather than specific transports, or downstream transports could lose symbol resolution.
- Composite object lists can mask missing protocol pieces if Kconfig and Makefile drift apart.

## Test/build signals
- Primary signal is the presence of the expected `.o` or module artifact when the matching `CONFIG_*` symbol is enabled.
- Link-time failures against `btbcm_*` exported symbols would indicate Makefile/Kconfig mismatch for `CONFIG_BT_BCM`.
- The file’s sparse, declarative structure makes diffs high-signal for build wiring changes.
