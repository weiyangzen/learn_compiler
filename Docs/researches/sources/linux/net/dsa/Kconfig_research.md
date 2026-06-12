# Research: sources/linux/net/dsa/Kconfig

## Purpose
This Kconfig file defines the Distributed Switch Architecture core option and the selectable DSA tagging protocol drivers.

## Important APIs and Data Structures
The main symbol is `NET_DSA`, a tristate "Distributed Switch Architecture" option. It depends on compatible bridge and HSR configurations, `INET`, and `NETDEVICES`, and selects `GRO_CELLS`, `NET_SWITCHDEV`, `PHYLINK`, and `NET_DEVLINK`. The remaining symbols are tag-driver options such as `NET_DSA_TAG_DSA`, `NET_DSA_TAG_BRCM`, `NET_DSA_TAG_OCELOT`, `NET_DSA_TAG_SJA1105`, and others.

## Control Flow
Enabling `NET_DSA` opens the nested tag-driver menu. Switch drivers are expected to select the tag drivers they need, while users may also enable taggers directly. Common tagger symbols such as `NET_DSA_TAG_BRCM_COMMON` and `NET_DSA_TAG_DSA_COMMON` group shared object files.

## Dependencies
The DSA core depends on bridge/switchdev infrastructure, PHYLINK, devlink, network devices, and optional HSR compatibility. Some taggers select extra helpers such as `PACKING`.

## Integration Points
This file controls whether the DSA core objects from the local Makefile are built and which tag protocol modules are available for runtime autoloading by name or protocol ID.

## Risks
Missing tag-driver selection can cause DSA switch probe deferral or failure when `dsa_tag_driver_get_by_id()` cannot find the protocol. Dependency expressions keep DSA aligned with bridge/HSR build modes; mismatched built-in/module combinations can otherwise break symbol availability.

## Test and Build Signals
Kconfig signals include `NET_DSA` being selectable only with required networking dependencies and tagger choices building as expected. Runtime probe logs that report "No tagger for this switch" point back to missing tagger configuration.
