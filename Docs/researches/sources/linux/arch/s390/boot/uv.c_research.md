# Research: sources/linux/arch/s390/boot/uv.c

## Purpose
This file captures ultravisor-related state needed during early boot. It queries UV capabilities, records protected-virtualization guest and host flags in preserved boot data, and constrains later layout decisions when protected virtualization is active or requested.

## Important APIs/Data Structures
Important preserved globals are prot_virt_guest, prot_virt_host, and uv_info. The exported functions are uv_query_info, adjust_to_uv_max, and sanitize_prot_virt_host. Internally, is_prot_virt_host_capable centralizes the policy checks that can disable host protected virtualization even if the command line requested it.

## Control Flow
uv_query_info first checks facility 158, then issues UVC_CMD_QUI and copies supported fields from the returned control block into uv_info when CONFIG_KVM is enabled. It also marks prot_virt_guest when the required UV calls are advertised. adjust_to_uv_max clamps a limit to uv_info.max_sec_stor_addr for protected-virtualization hosts, and sanitize_prot_virt_host rewrites the host flag after checking command-line intent, guest mode, hardware support, kdump state, and dump IPL mode.

## Dependencies
It depends on asm uv and boot_data structures, facility detection, preserved sections, and the oldmem and IPL dump state maintained elsewhere in the boot flow.

## Integration Points
startup.c calls uv_query_info very early and sanitize_prot_virt_host after other environment discovery steps. setup_kernel_memory_layout uses adjust_to_uv_max to keep modules and vmalloc under the secure-storage limit when required.

## Risks
Protected-virtualization policy is a cross-cutting constraint, so stale uv_info or incorrect host-capability checks can yield an address space layout that later secure-guest operations cannot use. The code also deliberately ignores UVC_RC_MORE_DATA, which is pragmatic but means new UV fields can be silently left unread until the struct is updated.

## Test/Build Signals
Runtime validation comes from protected-virtualization command-line behavior, UV capability-dependent layout decisions, and preserved uv_info fields being available to later kernel code. Build-time signals are successful compilation against the asm UV interfaces and KVM-gated structure fields.
