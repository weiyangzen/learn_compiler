# Research: sources/linux/drivers/crypto/ccp/sp-dev.h

## Purpose
Defines the shared SP hardware-description model, parent `struct sp_device`, and the compile-time feature gates that allow the same bus code to support CCP-only, PSP-only, or combined devices.

## Important APIs/Data Structures
- `struct ccp_vdata`, `struct sev_vdata`, `struct tee_vdata`, `struct platform_access_vdata`, and `struct psp_vdata` describe hardware register layouts and feature tables for child blocks.
- `struct sp_dev_vdata` selects the BAR and optional CCP/PSP vdata bundle for one transport-specific device ID.
- `struct sp_device` stores transport details, DMA attribute data, bus callbacks for master selection, IRQ routing, and opaque child pointers.
- Macros such as `PLATFORM_FEATURE_DBC`, `PLATFORM_FEATURE_HSTI`, and `PSP_FEATURE(psp, feat)` define platform-feature discovery semantics.

## Control Flow
- This header encodes the top-level architecture: bus drivers populate `sp_device`, then generic SP code conditionally initializes CCP and PSP children based on which vdata pointers are non-null.
- Inline stubs under `#ifdef CONFIG_CRYPTO_DEV_SP_CCP` and `#ifdef CONFIG_CRYPTO_DEV_SP_PSP` keep callers simple when features are compiled out.

## Dependencies
- Pulls in core kernel synchronization, waitqueue, IRQ, and DMA pool types.
- Depends on both CCP and PSP child implementations for the non-stub function declarations.

## Integration Points
- Used by all bus and child driver files in this subset.
- The vdata structures defined here are populated concretely in `sp-pci.c` and `sp-platform.c`.

## Risks
- Hardware register layouts and feature-bit meanings are centralized here; any mismatch propagates widely.
- `void *ccp_data` and `void *psp_data` mirror the PSP header’s untyped-child approach, reducing compile-time isolation.

## Test/Build Signals
- The conditional inline stubs are a strong build signal that many call sites are compiled regardless of child-feature presence.
- Effective testing should cover at least one build with PSP enabled and one without, because control flow changes at compile time.
