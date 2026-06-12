# Research: sources/linux/drivers/crypto/ccp/hsti.c

## Purpose
Publishes PSP-reported security attributes through sysfs and, on platforms that require it, populates those attributes by issuing an HSTI platform-access query. It also emits operator-facing notices for TSME/SME combinations.

## Important APIs/Data Structures
- `psp_security_attr_group` is the exported sysfs attribute group containing booleans such as `fused_part`, `boot_integrity`, `tsme_status`, and `rom_armor_enforced`.
- `psp_init_hsti()` is the public initialization hook used by the PSP core.
- `psp_populate_hsti()` issues `PSP_CMD_HSTI_QUERY` using a small packed `struct hsti_request`.
- The `security_attribute_show()` macro generates the repetitive sysfs show handlers directly from `psp->capability` bitfields.

## Control Flow
- If `psp->capability.security_reporting` is already set, init is effectively a no-op and existing capability bits are trusted.
- Otherwise, if the platform advertises the HSTI feature, `psp_populate_hsti()` allocates a request buffer, sends a platform-access mailbox command, validates `header.status`, then ORs the returned `hsti` bits into `psp->capability.raw`.
- Once security reporting is available, sysfs visibility is enabled via `psp_security_is_visible()`.
- Post-population, `psp_init_hsti()` emits notices when TSME is active, distinguishing the cases where SME is also active versus unnecessary.

## Dependencies
- Depends on `psp-dev.h` for capability storage and `hsti.h` for the exported attribute group declaration.
- Uses `psp_send_platform_access_msg()` and platform feature gating from the SP/PSP stack.
- Uses `cc_platform_has(CC_ATTR_HOST_MEM_ENCRYPT)` to compare firmware-reported TSME with CPU/platform SME state.

## Integration Points
- The attribute group is exposed by PCI probe code through `sp-pci.c` device groups.
- `psp_init_hsti()` is called from `psp_init()` after platform-access and DBC initialization.
- Updates the same `psp->capability` bitfield read by sysfs and other PSP feature consumers.

## Risks
- The file relies on bit-packing into `psp->capability.raw`; incorrect offsets would silently mislabel sysfs security attributes.
- HSTI population failure aborts PSP init, so firmware/platform-access regressions can suppress the entire PSP subdevice.
- Attribute visibility is binary for the whole group once `security_reporting` is set, even if some bits are stale or firmware-specific.

## Test/Build Signals
- The strongest runtime signal is the presence or absence of the sysfs files under the PSP PCI device.
- Debug logging on failed HSTI queries and notices on TSME status provide operator-visible traces.
- The file is guarded functionally by `PSP_FEATURE(psp, HSTI)` and the exported attribute group is only useful when PSP support is built.
