# Research: sources/linux/drivers/s390/crypto/Makefile

## Purpose
This Makefile wires the s390 crypto driver objects into Kbuild. It groups AP bus, zcrypt, protected-key, handler, and VFIO AP objects according to configuration symbols.

## Important APIs/Data Structures
The important build variables are `ap-objs`, `zcrypt-objs`, `pkey-objs`, `pkey-cca-objs`, `pkey-ep11-objs`, `pkey-pckmo-objs`, `pkey-uv-objs`, and `vfio_ap-objs`. `obj-$(CONFIG_...)` entries select the resulting modules or built-in objects.

## Control Flow
Kbuild first builds the AP bus object group when `CONFIG_AP` is enabled. `zcrypt.o` aggregates API, card, queue, message-type, and CCA/EP11 misc objects when `CONFIG_ZCRYPT` is enabled; adapter drivers also depend on that selection. The protected-key base/API/sysfs code forms `pkey.o`, while CCA, EP11, PCKMO, and UV handlers are separate optional modules.

## Dependencies
Comments document build-level dependencies: zcrypt code depends on AP bus support, adapter drivers depend on AP and zcrypt, and pkey handlers are split by feature config.

## Integration Points
The listed source files in this work item map into `ap.o`, `pkey.o`, and `pkey-cca.o`. This file also places VFIO AP beside the AP/zcrypt stack but separate from vfio-ccw.

## Risks
Object grouping affects module names used by runtime `request_module()` calls in pkey base. Misplacing handler objects would prevent protected-key dispatch from finding CCA/EP11/PCKMO/UV implementations.

## Test/Build Signals
Build signals are successful Kbuild resolution for relevant configs: `CONFIG_AP`, `CONFIG_ZCRYPT`, `CONFIG_PKEY`, `CONFIG_PKEY_CCA`, and related handler options.
