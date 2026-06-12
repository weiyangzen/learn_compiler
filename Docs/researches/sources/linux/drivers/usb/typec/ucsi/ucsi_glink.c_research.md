# Research: sources/linux/drivers/usb/typec/ucsi/ucsi_glink.c

## Purpose
This file implements the Qualcomm PMIC Glink transport for UCSI. It exposes a `struct ucsi` instance whose commands are translated into PMIC Glink read/write messages and whose notifications are converted into UCSI core connector updates.

## Important APIs and Data Structures
The central state is `struct pmic_glink_ucsi`, holding the Glink client, UCSI handle, read/write completions, a transaction mutex, registration work, notification work, PDR state, and optional per-port orientation GPIOs. The transport protocol uses packed read/write/notify message structures with `UC_UCSI_READ_BUF_REQ`, `UC_UCSI_WRITE_BUF_REQ`, and `UC_UCSI_USBC_NOTIFY_IND` opcodes. `pmic_glink_ucsi_ops` supplies UCSI callbacks for version, CCI, message-in, control, connector update, and connector status.

## Control Flow
Probe allocates state, creates the UCSI device, applies SoC quirks from the parent compatible, reads connector child nodes for orientation GPIOs, and registers a PMIC Glink client. Reads and writes serialize on `ucsi->lock`, send a request, then wait up to five seconds for the matching completion. Glink callbacks copy validated read buffers, complete write acknowledgements, or schedule notification work. PDR service changes schedule registration work, which registers UCSI only while the PD service is running.

## Dependencies
The file depends on the UCSI core, Qualcomm PMIC Glink and PDR APIs, auxiliary bus probing, firmware node properties, GPIO descriptors, Type-C orientation APIs, and SoC compatible matching.

## Integration Points
The driver binds as auxiliary device `pmic_glink.ucsi`. It integrates with PMIC Glink owner `PMIC_GLINK_OWNER_USBC`, UCSI core registration, Type-C port orientation reporting, and UCSI quirk flags such as `UCSI_NO_PARTNER_PDOS`, `UCSI_DELAY_DEVICE_PDOS`, and `UCSI_USB4_IMPLIES_USB`.

## Risks
Transaction correctness depends on Glink replies arriving before timeout and matching the active request while the shared lock is held. Buffer sizing changes between UCSI v1 and v2 are sensitive because replies are parsed differently before version discovery. Registration state crosses Glink callback, PDR callback, and workqueue contexts. Orientation GPIO numbering is limited to three ports.

## Test and Build Signals
Build signals include successful compilation with PMIC Glink, PDR, GPIO, auxiliary bus, and UCSI support. Runtime signals are UCSI registration after PD service-up, no five-second read/write timeouts, connector-change notifications reaching UCSI core, correct orientation updates from GPIOs, and clean unregister on auxiliary removal or PD service-down.
