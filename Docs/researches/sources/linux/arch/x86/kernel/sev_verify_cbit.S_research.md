# Research: sources/linux/arch/x86/kernel/sev_verify_cbit.S

## Purpose
Performs an early-boot AMD SEV validation step to confirm that the hypervisor-reported C-bit position is correct before the kernel switches to a new long-mode page table.

## Important APIs and Data Structures
- Single assembly entry point: `sev_verify_cbit`.
- Uses global state such as `sme_me_mask`, `sev_status`, and `sev_check_data`.
- Manipulates control registers `CR3` and `CR4` directly.

## Control Flow
The function first exits quickly if memory encryption is not active or if the guest is not under SEV. Otherwise it saves `CR4`, disables global pages, loops on `RDRAND` until it gets entropy, stores the random value in encrypted memory, saves the current `CR3`, switches to the new page table from `%rdi`, and compares the stored value against the original register value. It then restores the old page table and `CR4`. If the comparison fails, it invalidates the stack and enters a permanent `hlt` loop to prevent forward progress. On success it returns the input page-table pointer in `%rax`.

## Dependencies
Built only when AMD memory encryption support is present. Assumes mandatory `RDRAND` availability for SEV guests and relies on early-boot identity and symbol mappings remaining valid across the temporary `CR3` switch.

## Integration Points
This routine is part of the SEV boot path and protects the transition into the kernel's new page tables. It is a hard gate for trusting encrypted guest memory semantics.

## Risks
If the C-bit is wrong and the check were skipped, the guest could misinterpret encrypted memory as plaintext and continue in an unsafe state. The function is intentionally fail-stop, which means false positives are fatal. It also assumes no interrupts/exceptions should be allowed to recover from the halted failure path.

## Test/Build Signals
There are no direct selftests in this file. Validation comes from successful SEV guest boot on correct hypervisors and deliberate failure on corrupted C-bit configuration. Build coverage is gated by `CONFIG_AMD_MEM_ENCRYPT`.
