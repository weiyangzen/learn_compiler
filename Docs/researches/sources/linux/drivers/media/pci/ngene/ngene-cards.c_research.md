# Research: sources/linux/drivers/media/pci/ngene/ngene-cards.c

## Purpose
This file contains nGene card-specific definitions, PCI ID matching, module init/exit, and demod/tuner probing logic. It maps supported subsystem IDs to `struct ngene_info` profiles and supplies attachment callbacks consumed by the core channel initialization path.

## Important APIs/Data Structures
- `ngene_id_tbl` maps nGene vendor/device/subsystem IDs to `struct ngene_info` instances.
- `struct ngene_info` instances describe IO modes, frontend/tuner config pointers, attach callbacks, LNB settings, TS feature setup indices, firmware version, and MSI support.
- `cineS2_probe()` detects DuoFlex/XO2 modules and older STV0900/DRXK/STV0367 devices.
- `ngene_port_has_cxd2099()` probes the CI controller used by `ngene-core.c`.
- Module entry/exit register and unregister the `pci_driver`.

## Control Flow
PCI probe begins through the driver registered here, then delegates to `ngene_probe()` in the core. During channel setup, core code calls profile-specific `demod_attach[]` and `tuner_attach[]` functions. These helpers use I2C probes, attach demod and tuner modules, wrap gate-control callbacks where shared PLL locking is needed, and configure special XO2 modules. EEPROM helpers support DRXD oscillator deviation read/write callbacks.

## Dependencies
The file depends on the internal `ngene.h` ABI plus many frontend/tuner headers selected by Kconfig. It relies on the nGene I2C adapter implementation, DVB attach/probe helpers, and PCI core error-handler APIs.

## Integration Points
`ngene-core.c` consumes `driver_data` from the PCI table as `dev->card_info`. `ngene_port_has_cxd2099()` is called by `cxd_attach()` before CI setup. The attach functions populate `chan->fe`, `chan->fe2`, `chan->demod_type`, `chan->gate_ctrl`, and I2C client fields that core teardown later releases.

## Risks
Many attach failures are converted to `-ENODEV`, but `init_channel()` in the core can still return zero from its error path, so partially missing hardware may degrade silently. XO2 support depends on hard-coded IDs and speed setup. EEPROM writes are byte-at-a-time and poll with sleeps, which is conservative but slow and error-prone if I2C is unstable.

## Test/Build Signals
Build requires all referenced frontend and tuner headers. Runtime signals include the card name from the selected `ngene_info`, demod/tuner attach messages, XO2 detection logs, and module registration through the `ngene` PCI driver.
