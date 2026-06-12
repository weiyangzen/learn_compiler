# Research: sources/linux/drivers/accel/habanalabs/common/security.c

## Purpose
This file implements common security-configuration utilities for HabanaLabs hardware blocks. It prepares protection-bit arrays, unsecures selected registers or register ranges, writes protection state into hardware, acknowledges protection violations, and iterates special blocks to read global security errors.

## Important APIs and Data Structures
- `hl_unsecure_register`, `hl_unsecure_registers`: clear security bits for individual registers.
- `hl_init_pb_with_mask`, `hl_init_pb`, `hl_init_pb_ranges_with_mask`, `hl_init_pb_ranges`, `hl_init_pb_single_dcore`, `hl_init_pb_ranges_single_dcore`: build and apply protection-bit configurations across dcores/instances.
- `hl_ack_pb_with_mask`, `hl_ack_pb`, `hl_ack_pb_single_dcore`: acknowledge security-violation state in hardware.
- `hl_config_glbl_sec`, `hl_secure_block`: low-level helpers that write or clear `struct hl_block_glbl_sec` arrays.
- `hl_check_for_glbl_errors`, `hl_iterate_special_blocks`: generic special-block error scan framework.
- `hl_glbl_error_cause[]`: textual decode table for global error causes.
- Key structures come from `security.h`: `hl_special_block_info`, `hl_special_blocks_cfg`, `hl_skip_blocks_cfg`, `iterate_special_ctx`.

## Control Flow
- Register-unsecuring starts by locating the containing protection block with `hl_get_pb_block`, converting a register offset into a bit index, and clearing that bit in the chosen `sec_array`.
- Range-based variants repeat that operation for every 32-bit register in the range.
- `hl_secure_block` initializes a protection template by zeroing each block's `sec_array`, meaning everything is protected by default.
- `hl_init_pb_with_mask` and related helpers allocate a temporary array of `hl_block_glbl_sec`, secure everything, selectively unsecure allowed registers or ranges, then apply the resulting template to every enabled dcore/instance by calling `hl_config_glbl_sec`.
- `hl_config_glbl_sec` writes all `HL_BLOCK_GLBL_SEC_LEN` words of each block into MMIO. On PLDM systems it sleeps briefly before programming.
- Acknowledge helpers iterate the same dcore/instance topology and call `hl_ack_pb_security_violations`, which reads per-block error cause/address registers, prints them through an ASIC callback, and writes the cause register back to clear it.
- Global-error scanning for special blocks uses a second framework. `hl_check_for_glbl_errors` prepares an iterator context and calls `hl_iterate_special_blocks`, which walks every described special block instance while honoring skip-by-type, skip-by-range, and optional skip-hook exclusions.
- For each eligible block, `hl_read_glbl_errors` computes the driver-visible block base, reads global error cause/address registers, logs decoded messages using `hl_glbl_error_cause`, and acknowledges the cause register.

## Dependencies
- Includes the common driver header and relies on security-related macros and types from `security.h`.
- Uses MMIO macros `RREG32` and `WREG32`, ASIC callbacks such as `pb_print_security_errors`, and many `asic_prop` fields (`special_blocks`, `skip_special_blocks_cfg`, `cfg_base_address`, `glbl_err_max_cause_num`).
- Uses Linux allocation and range helpers.

## Integration Points
- This file is a shared security utility layer for ASIC-specific protection-bit tables and special-block descriptions.
- ASIC-generated security metadata populate `asic_prop.special_blocks` and skip configuration, which this file interprets generically.
- Runtime diagnostics integrate with fault handling and bring-up flows through `hl_check_for_glbl_errors` and the PB acknowledge helpers.

## Risks
- Range helpers assume 32-bit register spacing and block-local offsets; malformed ranges or mis-sized block arrays can silently build wrong protection templates.
- `hl_init_pb_with_mask` does not check the return value from `hl_unsecure_registers`, while the range-based variant does. A register-unsecure failure in the non-range path can therefore be dropped before hardware programming.
- `hl_init_pb_ranges_single_dcore` also ignores the return value from `hl_unsecure_registers_range`, which is another silent-failure surface.
- Security error decoding trusts `glbl_err_max_cause_num` and the static cause table to stay aligned.
- Address translation from firmware block base to driver base subtracts only the low 32 bits of `cfg_base_address`; correctness depends on the MMIO addressing contract.

## Test/Build Signals
- This file is runtime-oriented and has no self-tests; validation signals are build success plus hardware-side logs from PB violations and global error checks.
- Negative cases are explicit through `-EINVAL`, `-EDOM`, and `-ENOMEM` returns in the configuration builders.
- Useful targeted testing would cover skipped block iteration, masked instance selection, and intentional PB violations to verify acknowledge/logging behavior.
