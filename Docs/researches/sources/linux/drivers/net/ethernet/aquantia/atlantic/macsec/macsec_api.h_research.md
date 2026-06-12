# Research: sources/linux/drivers/net/ethernet/aquantia/atlantic/macsec/macsec_api.h

## Purpose
This header defines the public MACsec MSS API for the Atlantic driver. It publishes table sizes, row offsets, and function prototypes for reading/writing ingress and egress table records, reading counters, clearing counters, and managing egress SA expired status.

## Important APIs/Data Structures
Important constants are `NUMROWS_*` and `ROWOFFSET_*` for ingress pre/post control, pre/post class, SC, SA, SA key, and egress control/class/SC/SA/SA key tables. The function prototypes use `struct aq_hw_s` plus record/counter structures from `macsec_struct.h`, including `aq_mss_set_egress_class_record`, `aq_mss_get_ingress_sa_counters`, `aq_mss_clear_egress_counters`, and `aq_mss_set_egress_sa_threshold_expired`.

## Control Flow
There is no executable control flow. The header defines the caller-visible operation set and the index limits enforced by `macsec_api.c`.

## Dependencies
It includes `aq_hw.h` for the hardware handle and `macsec_struct.h` for all record/counter payload types. It depends on `macsec_api.c` for implementation.

## Integration Points
This is the contract used by the Atlantic MACsec orchestration code to program hardware tables. It hides raw MDIO and register details while preserving explicit table indices for callers that manage policy rows.

## Risks
Table size constants must match hardware and implementation packing. Public APIs expose raw row indices, so callers can overwrite policy entries if they reuse an index incorrectly. The egress SA key row offset is unusual (`96`) and the implementation splits key storage across rows, making offset changes particularly risky.

## Test/Build Signals
Compilation confirms all referenced struct types are visible and all prototypes match definitions. Runtime test signals include successful table index boundary handling and set/get parity for all declared table APIs.
