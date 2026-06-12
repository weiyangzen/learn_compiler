# Research: sources/linux/drivers/platform/x86/amd/hsmp/plat.c

## Purpose
`plat.c` is the legacy non-ACPI AMD HSMP probing path. It creates a platform device on supported AMD families, accesses HSMP mailbox registers through SMN, and exposes per-socket metrics sysfs groups.

## Important APIs/Data Structures
It uses the shared `struct hsmp_plat_device` and `struct hsmp_socket`. Mailbox offsets are fixed SMN offsets, with a special message-ID offset for family 0x1A model 0h. Static bin-attribute groups cover up to `MAX_AMD_NUM_NODES` sockets.

## Control Flow
Device init first refuses to run when an ACPI HSMP device is present, then checks legacy AMD family/model support. It gets socket count from `amd_num_nodes`, registers the platform driver, and creates a platform device. Probe allocates socket state, initializes each socket with SMN offsets and semaphores, tests the mailbox, caches protocol version, maps metrics table on protocol v6, optionally registers hwmon sensors, then registers the shared misc device. Remove deregisters the misc device.

## Dependencies
It depends on AMD node/SMN access (`amd_smn_hsmp_rdwr`, `amd_num_nodes`), CPU family/model data, platform device APIs, sysfs groups, and common HSMP exports.

## Integration Points
It shares `/dev/hsmp`, HWMON, and metrics-bin behavior with the ACPI path but discovers hardware from CPU topology instead of firmware objects.

## Risks
Legacy family/model allowlisting must be kept current but should not overlap ACPI systems. Static eight-socket sysfs groups rely on `MAX_AMD_NUM_NODES == 8`. Fixed SMN offsets are firmware and family sensitive.

## Test/Build Signals
Runtime validation should cover ACPI-present refusal, allowed and disallowed CPU models, socket count bounds, mailbox tests on each socket, protocol-v6 metrics visibility, and misc device registration.
