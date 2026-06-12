# Research: sources/linux/arch/riscv/kernel/hibernate.c

## Purpose
Implements the RISC-V architecture half of hibernation: header save/restore, CPU context preservation, temporary resume page-table construction, relocation of restore code, and resume CPU management.

## Important APIs/Data Structures
- State: `sleep_cpu`, `resume_pg_dir`, `hibernate_cpu_context`, `relocated_restore_code`, and private `resume_hdr`.
- Header helpers: `arch_hibernation_header_save()` and `arch_hibernation_header_restore()`.
- Suspend/resume entry points: `swsusp_arch_suspend()` and `swsusp_arch_resume()`.
- Temporary mapping builders: `temp_pgtable_map_pte/pmd/pud/p4d()` and `temp_pgtable_mapping()`.
- `relocate_restore_code()` and `hibernate_resume_nonboot_cpu_disable()`.

## Control Flow
When creating a hibernation image, `arch_hibernation_header_save()` records kernel-version invariants, the boot hart ID, current SATP, and the assembly resume entry. `swsusp_arch_suspend()` enters the CPU-suspend path, saves CSRs, and hands control to the generic image saver. On restore, the header is validated against the running kernel build, the original resume CPU is identified and optionally brought online, and `swsusp_arch_resume()` allocates a temporary page-table tree that maps the linear region executable/writable plus the resume entry page. It then copies the assembly restore code to a safe executable page and calls `hibernate_restore_image()` to overwrite memory back to the saved image before re-entering the suspended kernel state.

## Dependencies
Depends on architecture suspend helpers, page-table construction primitives, `set_memory_x()`, CPU hotplug/freeze support, memblock-safe page allocation from the hibernation core, and the assembly restore routines.

## Integration Points
Bridges the generic swsusp core to RISC-V-specific SATP, hart, and page-table behavior. It exports `hibernate_cpu_context` and `relocated_restore_code` for assembly consumers and coordinates with SMP resume logic.

## Risks
- Resume is bound to the original boot hart and exact kernel build string, so heterogeneous or mismatched resumes are intentionally rejected.
- Temporary page-table construction must map the right regions with the right permissions or the restore path will fault mid-resume.
- Safe-page allocations are intentionally leaked to the hibernation core; misuse outside this protocol would be problematic.

## Test/Build Signals
- `early_initcall(riscv_hibernate_init)` allocates the suspend context early.
- Runtime signals are successful suspend image save/restore and explicit error logs for mismatched kernels or unknown resume CPUs.
