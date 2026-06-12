# Research: sources/linux/drivers/crypto/hisilicon/hpre/hpre.h

## Purpose
Defines the shared HPRE driver contract between the hardware-management side (`hpre_main.c`) and the crypto-algorithm side (`hpre_crypto.c`). It centralizes queue sizing constants, debugfs bookkeeping types, submission queue entry format, capability table indices, and the small exported function surface used across the HPRE implementation.

## Important APIs/Data Structures
- `struct hpre`: wraps the common `struct hisi_qm` with HPRE-specific debug state and a status word.
- `struct hpre_debug`, `struct hpre_dfx`, `struct hpre_debugfs_file`: define HPRE-specific debug counters and debugfs control files layered on top of the generic QM debugfs support.
- `struct hpre_sqe`: the hardware submission queue entry format used by `hpre_crypto.c` when programming RSA/DH/ECDH requests.
- `enum hpre_alg_type`: hardware algorithm opcodes such as `HPRE_ALG_NC_NCRT`, `HPRE_ALG_NC_CRT`, `HPRE_ALG_DH`, `HPRE_ALG_ECC_MUL`, and `HPRE_ALG_CURVE25519_MUL`.
- `enum hpre_cap_table_type`: logical indices used to query capability and error-mask fields from hardware capability tables.
- Exported interfaces:
  - `struct hisi_qp *hpre_create_qp(u8 type);`
  - `int hpre_algs_register(struct hisi_qm *qm);`
  - `void hpre_algs_unregister(struct hisi_qm *qm);`
  - `bool hpre_check_alg_support(struct hisi_qm *qm, u32 alg);`

## Control Flow
This header does not execute runtime logic itself, but it shapes most HPRE control flow. `hpre_main.c` populates `struct hpre` and the debugfs-related structures, advertises capabilities using the `enum hpre_cap_table_type` indices, and implements `hpre_create_qp()` and `hpre_check_alg_support()`. `hpre_crypto.c` constructs `struct hpre_sqe` instances using the opcode and size constants here, updates `struct hpre_debug` counters through the embedded `struct hpre`, and calls the exported queue-allocation and capability helpers.

## Dependencies
- `linux/hisi_acc_qm.h` for the common queue-manager and queue-pair types.
- Linux list and spinlock primitives for debugfs structures.
- Matching definitions in `hpre_main.c` and `hpre_crypto.c`; this header is the shared ABI between them.

## Integration Points
- Provides the one common type layer that lets the hardware-facing and crypto-facing halves of HPRE build as a single module.
- Encodes how generic QM instances are specialized into HPRE instances and how HPRE-specific debugfs counters hang off the common debug hierarchy.
- Lets the crypto layer remain mostly agnostic about PCI probing details while still obtaining QPs, capability checks, and debug counters through `struct hpre` and the exported functions.

## Risks
- `struct hpre_sqe` is hardware-facing, so any field-layout mistake here would corrupt every submitted request.
- Capability table enums must stay aligned with the tables in `hpre_main.c`; reordering either side without care would silently misinterpret hardware capability data.
- The header mixes debugfs, hardware format, and algorithm metadata, so seemingly local edits can ripple into multiple subsystems.

## Test/Build Signals
- Build success across both `hpre_main.c` and `hpre_crypto.c` is the immediate signal that shared declarations remain consistent.
- Runtime signals include correct QP creation, valid SQE formatting, and working HPRE debugfs counters/files, all of which depend on this shared contract.
- Capability-driven behavior such as enabling ECC or specific algorithms depends on these enums matching the hardware query tables exactly.
