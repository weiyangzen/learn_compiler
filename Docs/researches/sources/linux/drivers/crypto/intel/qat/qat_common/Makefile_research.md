# Research: sources/linux/drivers/crypto/intel/qat/qat_common/Makefile

## Purpose
This is the shared Kbuild contract for the common Intel QAT core. It builds `intel_qat.o` from the reusable transport, firmware, admin, reset, crypto, compression, PM, RL, and optional debug/SR-IOV pieces used by all family drivers in this subset.

## Important APIs/Data Structures
Important data is the mandatory `intel_qat-y` object list, the `CONFIG_DEBUG_FS` and `CONFIG_PCI_IOV` conditional object lists, and the `DEFAULT_SYMBOL_NAMESPACE` compile flag.

## Control Flow
Kbuild always links the mandatory common objects when `CONFIG_CRYPTO_DEV_QAT` is enabled, then conditionally appends debugfs, SR-IOV, or error-injection objects. Runtime behavior is entirely provided by the compiled sources named here.

## Dependencies
It depends on the full common source set and on the build configuration toggles that gate optional features.

## Integration Points
Every per-family module in the subset depends on this file indirectly because the family modules call into symbols supplied by `intel_qat.o`.

## Risks
Feature placement mistakes are the main risk. Moving a source between mandatory and conditional lists can change runtime availability without any change in family driver code.

## Test/Build Signals
The strongest signal is a clean link of `intel_qat.o` across relevant config combinations. No dedicated tests live in the file.
