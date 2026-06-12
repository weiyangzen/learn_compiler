# Research: sources/linux/drivers/crypto/ccp/psp-dev.c

## Purpose
Implements the core Platform Security Processor subdevice: mailbox transport, interrupt handling, capability discovery, and initialization/teardown of subordinate PSP features such as SEV, TEE, SFS, platform-access, DBC, and HSTI.

## Important APIs/Data Structures
- `psp_mailbox_command()` is the base mailbox primitive for non-extended PSP commands.
- `psp_extended_mailbox_cmd()` wraps the generic mailbox path for `PSP_CMD_TEE_EXTENDED_CMD`.
- `psp_dev_init()` and `psp_dev_destroy()` are the SP-layer lifecycle entrypoints.
- `psp_set_sev_irq_handler()`, `psp_clear_sev_irq_handler()`, and `psp_get_master_device()` expose cross-module coordination hooks.
- `struct psp_device` is allocated here and filled with vdata, MMIO base, mutex, capability bits, and child-device pointers.

## Control Flow
- `psp_dev_init()` allocates `struct psp_device`, binds hardware register metadata from `sp->dev_vdata->psp_vdata`, reads the feature register via `psp_get_capability()`, disables interrupts, requests the PSP IRQ, registers the master device callback, then calls `psp_init()`.
- `psp_init()` conditionally initializes SEV, TEE, SFS, platform-access, DBC, and HSTI in that order. DBC is intentionally placed after platform-access because some platforms require it.
- `psp_mailbox_command()` serializes all mailbox access with `mailbox_mutex`, waits for readiness, optionally writes a command buffer physical address, writes the command field, and waits for response completion.
- Interrupts are funneled through `psp_irq_handler()`, which clears the status register and forwards SEV-relevant status to a registered SEV IRQ callback.
- `psp_restore()` only reinitializes TEE state after restore/resume, reflecting that TEE ring state is the PSP child feature with explicit resume work here.

## Dependencies
- Directly includes all PSP child-feature headers: `sev-dev.h`, `tee-dev.h`, `sfs.h`, `platform-access.h`, `dbc.h`, and `hsti.h`.
- Uses `sp_request_psp_irq()` and master-device hooks from the SP layer.
- Relies on `struct psp_vdata` register offsets supplied by bus-specific discovery code.

## Integration Points
- Acts as the bridge between bus-level SP discovery (`sp-dev.c`, `sp-pci.c`) and all PSP feature drivers.
- Supplies exported mailbox helpers used by DBC, SFS, and TEE/extended-command code.
- Master-device selection affects any feature implemented through `psp_get_master_device()`, especially SEV, platform-access, and TEE.

## Risks
- Child initialization is ordered and partially optional; failures after earlier child init can leave a partially initialized PSP stack if cleanup paths diverge elsewhere.
- Capability probing treats `0xffffffff` as broken BIOS MMIO filtering; on affected systems PSP is disabled while CCP may still remain active.
- The global master-device concept simplifies routing but is a structural risk on multi-device systems if topology rules ever change.

## Test/Build Signals
- Successful init is visible through `"psp enabled"` and child-feature notices.
- Build coverage is configuration-dependent because many children are behind `CONFIG_CRYPTO_DEV_SP_PSP` and subordinate feature availability bits.
- The mailbox helpers and exported symbols are central runtime seams; smoke testing should cover child init paths plus suspend/restore for TEE.
