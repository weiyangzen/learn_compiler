# Research: sources/linux/drivers/net/ethernet/netronome/nfp/nfpcore/nfp_target.c

## Purpose
This file decodes CPP target/action/token combinations into permitted push/pull access widths and translates island-addressed CPP IDs into target-addressed CPP IDs using the IMB table.

## Important APIs/Data Structures
Public APIs are `nfp_target_pushpull()` and `nfp_target_cpp()`. Internal helpers implement target-specific access width tables for NBI, MU, ILA, PCIe, crypto, XPB, CLS, QDR, and ARM, plus address encoding helpers for basic targets, MU, and CT XPB.

## Control Flow
`nfp_target_pushpull()` switches on CPP target and, where needed, address ranges to return packed read/write width capabilities. `nfp_target_cpp()` checks whether a CPP ID already targets island 0; otherwise it reads target IMB mode fields, encodes the destination island into the address, and strips the island from the returned CPP ID.

## Dependencies
It depends on CPP ID macros from `nfp_cpp.h`, NFP target constants from `nfp6000/nfp6000.h`, Linux bit helpers, and printk.

## Integration Points
`nfp6000_pcie.c` calls `nfp_target_pushpull()` to choose BAR access widths. `nfp_cppcore.c` calls `nfp_target_cpp()` when allocating areas or using area caches with island IDs.

## Risks
Address encoding is hardware-specific and mode-dependent; wrong IMB interpretation can route accesses to the wrong island. Several QDR and MU paths deliberately reject or only validate ambiguous encodings.

## Test/Build Signals
Runtime signals include `Invalid CPP target`, `Can't encode CPP address`, and mismatch warnings from encoding helpers. Successful cross-island CPP reads/writes indirectly validate this file.
