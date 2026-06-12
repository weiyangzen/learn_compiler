# Research: sources/linux/include/rdma/signature.h

## Purpose
`signature.h` defines RDMA signature and T10-DIF protection metadata used when hardware validates or generates protection information for memory and wire domains.

## Important APIs/Data Structures
Capability enums include `ib_signature_prot_cap` for T10-DIF type support and `ib_signature_guard_cap` for CRC/checksum guard support. `enum ib_signature_type` distinguishes unprotected and T10-DIF domains, and `enum ib_t10_dif_bg_type` selects CRC or IP checksum guard calculation.

`struct ib_t10_dif_domain` describes a T10-DIF layout: guard type, protection interval, guard seed, application tag, reference tag, remap/escape behavior, and app-tag check mask. `struct ib_sig_domain` wraps a signature type and domain-specific attributes. `struct ib_sig_attrs` combines memory and wire domain descriptors with a check mask and metadata length. `struct ib_sig_err` reports guard, reference tag, or application tag failures with expected/actual values, offset, and key.

## Control Flow
Callers construct `ib_sig_attrs` to describe how data and protection information should be checked or transformed. RDMA read/write or MR registration code passes these attributes to hardware-capable verbs paths. On completion, signature errors can be reported with `ib_sig_err` and typed by `enum ib_sig_err_type`.

## Dependencies
This header uses only Linux base types directly. It is consumed by RDMA verbs, memory registration, and RDMA RW helpers that know how to program device-specific signature engines.

## Integration Points
The main integration point is protected I/O: memory domain settings describe host memory layout, wire domain settings describe transmitted layout, and `check_mask` selects which T10-PI bytes are validated. `rw.h` exposes `rdma_rw_ctx_signature_init()` for using these structures in RDMA READ/WRITE flows.

## Risks
Incorrect `pi_interval`, reference tag remap rules, escape flags, or check masks can silently reject valid I/O or accept corrupted protection information. Mixed memory/wire domain descriptions must match the block protocol and device capabilities. Error offsets and keys must be interpreted in the same domain as the failing operation.

## Test/Build Signals
Build signals are consumers using the enums and structs in verbs and RDMA RW code. Runtime signals include successful protected I/O, expected failures for injected guard/ref/app tag mismatches, correct metadata length handling, and device capability checks rejecting unsupported T10-DIF or guard modes.
