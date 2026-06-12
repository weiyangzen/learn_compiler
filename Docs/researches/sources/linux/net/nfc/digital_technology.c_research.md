# Research: sources/linux/net/nfc/digital_technology.c

## Purpose
`digital_technology.c` implements NFC Digital technology discovery and target-mode anti-collision/listen flows for NFC-A, NFC-B, NFC-F, ISO15693, MIFARE, Jewel, ISO-DEP, and NFC-DEP target discovery.

## Important APIs/data structures
- Packed request/response structures model SDD, SEL, SENSB, ATTRIB, SENSF, ISO15693 inventory, and related activation frames.
- `digital_in_send_sens_req()`, `digital_in_send_sensb_req()`, `digital_in_send_sensf_req()`, and `digital_in_send_iso15693_inv_req()` start initiator polling for each RF technology.
- `digital_in_recv_sens_res()`, `digital_in_recv_sdd_res()`, `digital_in_recv_sel_res()`, `digital_in_recv_sensb_res()`, `digital_in_recv_sensf_res()`, and `digital_in_recv_iso15693_inv_res()` validate responses and build `struct nfc_target`.
- `digital_in_iso_dep_push_sod()` and `digital_in_iso_dep_pull_sod()` wrap/unwrap ISO-DEP I-block headers for Type 4 tags.
- Target-mode callbacks include `digital_tg_recv_sens_req()`, `digital_tg_recv_sensf_req()`, `digital_tg_recv_atr_or_sensf_req()`, `digital_tg_listen_nfca()`, `digital_tg_listen_nfcf()`, and `digital_tg_recv_md_req()`.

## Control flow
NFC-A polling configures RF technology/framing, sends SENS_REQ, validates SENS_RES, performs cascade-level SDD and SEL exchanges, and reports Jewel, MIFARE, NFC-DEP, or ISO14443 targets. ISO14443 Type 4 activation sends RATS and stores target frame size from ATS before reporting the target.

NFC-B polling sends SENSB_REQ, validates SENSB_RES protocol fields, derives frame size, sends ATTRIB_REQ, and reports ISO14443-B targets after ATTRIB response validation. NFC-F polling sends length-prefixed SENSF_REQ at 212F or 424F, validates CRC when needed, extracts NFCID2, and distinguishes NFC-DEP from Felica. ISO15693 polling sends inventory with high data rate and one slot, validates response flags, and fills ISO15693 target fields.

Target mode answers NFC-A SENS/SDD/SEL with generated IDs and NFC-DEP selection response, then waits for ATR_REQ. NFC-F target mode answers SENSF_REQ with generated NFCID2 and requested request data before routing to ATR or another SENSF handler. Listen-MD uses driver-reported RF technology to dispatch to the right target-mode receive path.

## Dependencies
This file depends on digital command queuing and hardware configuration from `digital_core.c`, CRC helpers and protocol constants from `digital.h`, NFC target structures from the NFC core, randomness for generated IDs, and NFC-DEP target activation in `digital_dep.c`.

## Integration points
`digital_core.c` installs these polling functions into its poll table and calls target-mode listen helpers. Successful discovery calls `digital_target_found()`, which reports targets to the NFC core. NFC-DEP target-mode flows hand off to `digital_tg_recv_atr_req()` in `digital_dep.c`.

## Risks
Technology activation requires exact frame lengths, CRC rules, cascade handling, BCC validation, and protocol bit interpretation. Unsupported ISO-DEP R/S-blocks and chaining limits can reject valid advanced tags. Target-mode generated IDs and response frames must match NFC-DEP expectations. Errors must free transient target allocations and continue polling without leaking skbs.

## Test/build signals
Runtime signals include successful polling for NFC-A tags across cascade levels, MIFARE response handling, Type 4 RATS/ATS flow, NFC-B ATTRIB flow, NFC-F Felica/NFC-DEP detection, ISO15693 inventory detection, target-mode NFC-A and NFC-F listen activation, CRC failures causing polling to advance, and correct target fields delivered to `nfc_targets_found()`.
