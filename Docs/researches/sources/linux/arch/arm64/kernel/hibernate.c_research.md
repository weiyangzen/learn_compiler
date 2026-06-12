# Research: sources/linux/arch/arm64/kernel/hibernate.c

## Purpose
Implements the arm64-specific hibernation suspend/resume flow, including architecture header save/restore, safe executable-page creation, MTE tag preservation, EL2 vector handling, and coordination with crash-kernel protection.

## Important APIs/Data Structures
Important entry points are `arch_hibernation_header_save()`, `arch_hibernation_header_restore()`, `swsusp_arch_suspend()`, `swsusp_arch_resume()`, and `hibernate_resume_nonboot_cpu_disable()`. Supporting pieces include `create_safe_exec_page()`, MTE helpers `swsusp_mte_save_tags()/restore_tags()`, and `crash_prepare_suspend()/crash_post_resume()` interactions.

## Control Flow
Suspend rejects systems with CPUs stuck in kernel, enters `__cpu_suspend_enter()`, unprotects crash memory, optionally snapshots MTE page tags, records the sleeping CPU, and delegates to `swsusp_save()`. Resume builds a copied linear map, allocates a zero page and optional EL2 vectors, copies the assembly restore stub to a safe executable page, installs temporary EL2 vectors if needed, and calls the copied `hibernate_exit` routine to overwrite memory and reenter the restored kernel. On the restored side it cleans boot text, restores MTE tags, reprotects crash memory, clears suspend state, and re-enables Spectre-v4 mitigation state.

## Dependencies
Depends on CPU suspend/resume infrastructure, translation-table copy helpers, cache maintenance, optional MTE tag save/restore routines, crash dump reservation helpers, and the assembly stub in `hibernate-asm.S`. It is feature-gated by `CONFIG_HIBERNATION`, `CONFIG_ARM64_MTE`, and crash-dump support.

## Integration Points
Integrates with generic swsusp core, crashkernel reservation management, EL2/hyp vector setup, low-level TTBR manipulation, and the nonboot CPU freeze path. It also uses the preserved resume header to reconnect to the restored kernel state.

## Risks
The main risks are restoring over live text/page tables, mishandling EL2 reset when KASLR moved vectors, or losing MTE tags for tagged pages and hugetlb folios. Error paths that allocate temporary copies or zero pages must leave enough state for the generic hibernation core to recover. Crash-kernel protect/unprotect sequencing matters if suspend occurs on a kdump-capable system.

## Test/Build Signals
Runtime signals include errors for stuck CPUs, safe-page allocation failures, EL2-vector setup failures, and informational counts for saved/restored MTE pages. Build signals are the conditional MTE and crash-dump sections plus use of the `.hibernate_exit.text` region.
