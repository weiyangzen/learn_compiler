# Research: sources/linux/arch/x86/boot/startup/sme.c

## Purpose
Implements the early SME in-place kernel encryption path for x86_64 startup. It builds temporary encrypted and decrypted views of the kernel and initrd, calculates page-table storage requirements, and flips the necessary mappings before normal kernel execution proceeds.

## Important APIs/Data Structures
- Mapping helpers `sme_prepare_pgd`, `sme_populate_pgd_large`, `sme_populate_pgd`, and `__sme_map_range*` build temporary page tables over selected ranges.
- `sme_pgtable_calc` estimates how much page-table storage the work requires.
- `sme_encrypt_kernel` is the main orchestration routine that prepares work areas, builds mapping views, and performs the in-place encryption transition.
- `sme_enable` and `__pti_set_user_pgtbl` appear later in the file as exported startup-side SME hooks.

## Control Flow
The code starts with helpers to allocate and fill early page-table levels under the identity-mapped boot view. `sme_encrypt_kernel` checks whether SME is active without SEV, computes the kernel/initrd/workarea ranges, estimates and reserves page-table storage inside `.init.scratch`, constructs both encrypted and decrypted/write-protected aliases, and then performs the copy-and-remap steps needed to transition the kernel image safely. Separate helpers support enabling the SME mask and interacting with page-table state during this early window.

## Dependencies
Depends on low-level page-table macros, memory-encryption state, CoCo/SEV helpers, the startup mapping environment, and the special `.init.scratch` section placement guaranteed elsewhere.

## Integration Points
Called from `map_kernel.c` as part of the earliest x86_64 startup path when SME, but not SEV, is active. It feeds directly into the address-space fixups that precede normal kernel initialization.

## Risks
This is highly stateful, address-sensitive code: bad size calculations or mapping attributes can overwrite the kernel or initrd while they are being transformed. Because it runs before the normal MM system, debugging failures is inherently difficult.

## Test/Build Signals
Build signal is successful startup-object compilation under AMD memory-encryption support. Runtime signal is that SME systems boot with an encrypted kernel image and without corruption during the in-place transition.
