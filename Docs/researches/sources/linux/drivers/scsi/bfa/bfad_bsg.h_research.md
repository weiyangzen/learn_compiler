# Research: sources/linux/drivers/scsi/bfa/bfad_bsg.h

## Purpose
`bfad_bsg.h` defines the vendor-specific BSG ABI for the BFAD Fibre Channel driver. It assigns command numbers for `FC_BSG_HST_VENDOR` requests and declares the packed or plain C structures exchanged between user-space management tools and `bfad_bsg.c`.

## Important APIs/Data Structures
- The anonymous `IOCMD_*` enum is the command namespace consumed by `bfad_iocmd_handler()`.
- `struct bfa_bsg_gen_s` is the common minimal status header for simple commands.
- Families of `struct bfa_bsg_*` structs describe IOC, IOCFC, port, lport, rport, vport, fabric, rate limiting, FCPIM, itnim, PCI function, ABLK, FAA, CEE, SFP, flash, diagnostics, PHY, debug, boot, trunk, QoS, VF, LUN mask, throttle, TFRU, and FRUVPD commands.
- `struct bfa_bsg_fcpt_s` and alias `bfa_bsg_fcpt_t` describe FC ELS/CT pass-through parameters: VF, local/destination WWNs, timeout, CT sequence flag, class of service, and FC header.
- Packed `struct bfa_bsg_data` carries a user payload pointer and length for ELS/CT pass-through metadata.
- `bfad_chk_iocmd_sz()` validates exact payload size for variable-length commands that carry a header plus trailing data in the BSG payload.

## Control Flow
- User space chooses an `IOCMD_*` value in the FC BSG vendor command field and supplies the matching `struct bfa_bsg_*` payload.
- `bfad_bsg.c` casts the linearized BSG payload to the expected struct according to the command enum and fills status/result fields in place.
- For commands with trailing kernel-managed data, `bfad_chk_iocmd_sz()` compares the BSG payload length against `sizeof(header) + bufsz`.
- For ELS/CT pass-through, `struct bfa_bsg_data` is appended after `struct fc_bsg_request`; it points to a user buffer containing `bfa_bsg_fcpt_t`, which the implementation copies in and out around FCXP submission.

## Dependencies
- Includes `bfa_defs.h` and `bfa_defs_fcs.h` for BFA status codes, WWN/MAC types, adapter/port/diag/stat structs, and FCS definitions.
- Uses SCSI and FC types made visible by includers such as `struct scsi_lun`, `enum fc_cos`, and `struct fchs_s`.
- Mirrors many BFA service data structures by embedding them directly into the BSG ABI.

## Integration Points
- `bfad_bsg.c` is the direct consumer of every command ID and most structs in this header.
- User-space management tooling must match the enum order, struct layout, sizes, alignment, and endian expectations.
- `bfad_drv.h` and `bfad_im.h` provide the runtime object model that the command payloads address by BFAD number, VF ID, WWN, PCI function, or instance.

## Risks
- This is a stable user ABI in practice: reordering enum values, changing field sizes, or changing packing can break existing tools.
- Several structures carry 64-bit user addresses, so compat, alignment, and 32-bit user-space behavior need explicit care.
- The `bfad_chk_iocmd_sz()` macro requires exact sizing; if a handler forgets to use it for a variable payload, user-controlled lengths can become dangerous.
- Many structures embed large firmware or diagnostic result structs, making the ABI sensitive to definitions in other headers.
- `#pragma pack(1)` is limited to `struct bfa_bsg_data`; the rest of the structs use normal C ABI alignment, which must match user-space headers.

## Test/Build Signals
- Compile checks should include both kernel and any user-space header copy to catch enum or struct drift.
- ABI tests should validate `sizeof()` and key offsets for major `bfa_bsg_*` structs on supported architectures.
- Functional tests should pair each command ID with its expected payload and verify status propagation through `bfad_iocmd_handler()`.
