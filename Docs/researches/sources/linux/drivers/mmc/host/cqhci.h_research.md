# Research: sources/linux/drivers/mmc/host/cqhci.h

## Purpose

Defines the generic CQHCI register map, descriptor field encodings, crypto capability/configuration layouts, host state structure, host callback interface, register access wrappers, and exported CQHCI core prototypes used by CQHCI-capable MMC host drivers.

## Important APIs and Data Structures

- Register offsets and bit fields cover CQHCI version, capabilities, configuration, control, interrupt status/masks, task descriptor base addresses, doorbells, completion notifications, task error registers, and crypto registers.
- Descriptor macros encode task attributes, data-command fields, direct-command fields, crypto fields, and transfer descriptor address/length fields.
- `union cqhci_crypto_capabilities`, `union cqhci_crypto_cap_entry`, and `union cqhci_crypto_cfg_entry` model the CQHCI crypto register ABI.
- `struct cqhci_host` stores MMIO, `mmc_host`, descriptor table metadata, DMA addresses, slot counts, queue state, synchronization primitives, flags, quirks, and optional crypto capability state.
- `struct cqhci_host_ops` lets a host override register access, enable/disable sequencing, DCMD descriptor updates, transfer descriptor generation, and crypto profile ownership.
- Public functions include `cqhci_irq()`, `cqhci_init()`, `cqhci_pltfm_init()`, `cqhci_deactivate()`, `cqhci_set_tran_desc()`, `cqhci_suspend()`, and `cqhci_resume()`.

## Control Flow

The header itself has no runtime flow, but it shapes CQHCI execution. Host drivers allocate/fill `struct cqhci_host`, optionally set `ops`, call `cqhci_init()`, and route interrupts through `cqhci_irq()`. Register access goes through `cqhci_readl()` and `cqhci_writel()`, which call host-provided `read_l`/`write_l` callbacks when present or use relaxed MMIO access otherwise.

## Dependencies

It depends on Linux bit operations, bitfield helpers, spinlock/completion/wait types, I/O accessors, and MMC forward declarations. Crypto-related fields are compiled only under `CONFIG_MMC_CRYPTO`.

## Integration Points

`cqhci-core.c` consumes the register/descriptor definitions and owns most `struct cqhci_host` state transitions. `cqhci-crypto.c` consumes the crypto unions and config offsets. Platform/vendor host drivers include this header when adding CQHCI support around their own SDHCI/MMC hardware.

## Risks

The macros encode hardware ABI directly, so incorrect bit widths or shifts can cause silent descriptor corruption. `struct cqhci_host_ops` callbacks must preserve CQHCI core ordering guarantees around enable, disable, and descriptor writes. Crypto structures use little-endian register storage; code must convert appropriately when reading/writing hardware.

## Test and Build Signals

Compile coverage should include hosts using default MMIO access and hosts overriding accessors. CQHCI crypto builds validate the conditional fields and crypto descriptor macros. Runtime evidence includes correct CQHCI version parsing, successful descriptor programming, and clean interrupt handling through the exported API.
