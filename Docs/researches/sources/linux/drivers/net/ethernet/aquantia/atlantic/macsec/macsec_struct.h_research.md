# Research: sources/linux/drivers/net/ethernet/aquantia/atlantic/macsec/macsec_struct.h

## Purpose
This header defines the caller-facing C structures for Aquantia MACsec MSS table rows and counters. It documents the semantic fields used by egress and ingress control filters, classifiers, secure channels, secure associations, SAK keys, post-classification, and MIB counters.

## Important APIs/Data Structures
Key egress record structs are `aq_mss_egress_ctlf_record`, `aq_mss_egress_class_record`, `aq_mss_egress_sc_record`, `aq_mss_egress_sa_record`, and `aq_mss_egress_sakey_record`. Key ingress records are `aq_mss_ingress_prectlf_record`, `aq_mss_ingress_preclass_record`, `aq_mss_ingress_sc_record`, `aq_mss_ingress_sa_record`, `aq_mss_ingress_sakey_record`, `aq_mss_ingress_postclass_record`, and `aq_mss_ingress_postctlf_record`. Counter structs include egress SC/SA/common counters and ingress SA/common counters.

## Control Flow
There is no control flow. `macsec_api.c` treats these structs as logical records and packs/unpacks each field into hardware-defined 16-bit LUT words.

## Dependencies
The header uses `u32` from the kernel type environment. It is included by `macsec_api.h`, which exposes these types to callers.

## Integration Points
Higher-level MACsec configuration code fills these structs and passes them into `aq_mss_set_*` APIs. Counter structs returned by `aq_mss_get_*_counters` provide driver-visible telemetry for MACsec statistics.

## Risks
Most fields are `u32` even when hardware width is smaller; the implementation masks values on write, so callers may silently lose high bits. Key records contain AES-GCM key material and must be handled carefully by callers. Comments encode critical hardware semantics such as replay protection, AN rollover, validation mode, and action values; incorrect caller interpretation changes security behavior.

## Test/Build Signals
Build confirms the structures are available to API users. Runtime signals are set/get parity for representative records, correct key length handling, expected packet classification decisions, and sane counter increments under MACsec traffic.
