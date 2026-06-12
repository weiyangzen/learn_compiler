# Research: sources/linux/arch/x86/kernel/apic/x2apic_savic.c

## Purpose
`x2apic_savic.c` implements the Secure AVIC x2APIC backend for AMD SEV-SNP guests. It replaces normal x2APIC MSR register access with operations against per-vCPU APIC backing pages plus GHCB-mediated hypervisor interactions where required.

## Important APIs/data structures
- `struct secure_avic_page`: per-CPU APIC backing-page image.
- Global per-CPU pointer `savic_page`.
- Register helpers: `get_reg_bitmap()`, `update_vector()`, `savic_read()`, `savic_write()`, `savic_icr_write()`, `savic_eoi()`.
- IPI helpers: `send_ipi_dest()`, `send_ipi_allbut()`, `self_ipi()`, `send_ipi()`, and mask/all/self wrappers.
- Lifecycle hooks: `savic_setup()`, `savic_teardown()`, `savic_probe()`.
- Driver object: `apic_x2apic_savic`.

## Control flow
- `.probe()` requires both Secure AVIC platform support and `x2apic_mode`; otherwise it refuses or terminates the guest if the platform state is inconsistent.
- `savic_setup()` initializes the current CPU’s backing page, registers its GPA with the hypervisor, and enables Secure AVIC via `MSR_AMD64_SAVIC_CONTROL`.
- `savic_read()`/`savic_write()` split APIC registers into three categories:
  - GHCB-mediated accesses for timer/LVT registers that remain intercepted.
  - Direct backing-page reads/writes for ordinary x2APIC state.
  - Special handling for IRR/ALLOWED_IRR and ICR/self-IPI semantics.
- IPIs are injected by editing peer backing pages (or issuing self-IPI writes) and mirroring ICR state into the local backing page.
- `savic_eoi()` distinguishes level-triggered interrupts, sending a GHCB EOI only when the hypervisor must reevaluate interrupt state.

## Dependencies
- Requires SNP Secure AVIC platform capability, SEV/GHCB support, x2APIC mode, and APIC bitmap helpers such as `apic_set_vector()`/`apic_find_highest_vector()`.
- Uses native x2APIC operations for certain accelerated self-IPI/EOI cases.

## Integration points
- Registered as an APIC driver and can replace the normal x2APIC backend in SNP guests.
- Provides a custom `.update_vector` callback used by vector-management code to manipulate the Secure AVIC allowed-IRR bitmap.

## Risks
- Highly sensitive guest/hypervisor contract: GPA registration failure or incorrect page contents triggers guest termination.
- Register filtering is strict; unknown offsets log errors and misaligned IRR accesses are warned on, which indicates the backend expects exact register usage patterns.
- EOI handling differs for level vs edge interrupts; mistakes here can wedge virtual interrupt delivery.

## Test/build signals
- Runtime failure path is severe: `sev_es_terminate()` is used for unrecoverable setup inconsistencies.
- The file is recent and feature-gated by Secure AVIC capability, so effective validation is mostly platform/guest integration testing rather than generic x86 boot coverage.
