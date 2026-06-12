# Research: sources/linux/drivers/mmc/host/cqhci-crypto.h

## Purpose

Provides the small public interface between the CQHCI core and optional MMC inline encryption support. It exposes crypto initialization and request-time task descriptor encoding while compiling to no-op stubs when `CONFIG_MMC_CRYPTO` is disabled.

## Important APIs and Data Structures

- `cqhci_crypto_init(struct cqhci_host *host)` initializes or disables CQHCI crypto support.
- `cqhci_crypto_prep_task_desc(struct mmc_request *mrq)` returns the crypto bits for CQHCI task descriptor bits 64-127.
- The enabled implementation uses `mrq->crypto_ctx`, `mrq->crypto_key_slot`, and `mrq->crypto_ctx->bc_dun[0]`.
- The encoded descriptor fields come from `cqhci.h`: `CQHCI_CRYPTO_ENABLE_BIT` and `CQHCI_CRYPTO_KEYSLOT()`.

## Control Flow

With `CONFIG_MMC_CRYPTO`, callers invoke the real `cqhci_crypto_init()` from `cqhci-crypto.c`. During request preparation, `cqhci_crypto_prep_task_desc()` returns zero for unencrypted requests. For encrypted requests, it warns if the first DUN exceeds 32 bits, then returns the enable bit, keyslot, and low 32-bit DUN packed into a 64-bit descriptor word.

When `CONFIG_MMC_CRYPTO` is disabled, `cqhci_crypto_init()` returns success and `cqhci_crypto_prep_task_desc()` always returns zero, keeping the CQHCI core free of preprocessor conditionals.

## Dependencies

The header depends on MMC host definitions and `cqhci.h`. In the enabled branch it assumes MMC requests carry the block crypto fields supplied by the MMC/block layer crypto integration.

## Integration Points

`cqhci-core.c` calls `cqhci_crypto_init()` during host setup and calls `cqhci_crypto_prep_task_desc()` while preparing 128-bit task descriptors. `cqhci-crypto.c` provides the enabled initializer.

## Risks

The helper assumes CQHCI crypto has limited DUN support to 4 bytes, so any path that bypasses `cqhci_crypto_init()` could encode unsupported DUNs. Returning zero for no-crypto and disabled-crypto builds means descriptor preparation remains valid, but encrypted requests must not be submitted unless the MMC/block layer has accepted and assigned a keyslot.

## Test and Build Signals

Build both `CONFIG_MMC_CRYPTO=y` and `CONFIG_MMC_CRYPTO=n` to cover the real and stub paths. Runtime validation should inspect encrypted requests for the crypto enable bit and keyslot/DUN fields only when `mrq->crypto_ctx` is present.
