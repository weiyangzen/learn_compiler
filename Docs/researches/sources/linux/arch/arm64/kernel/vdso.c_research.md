# Research: sources/linux/arch/arm64/kernel/vdso.c

## Purpose
- Initializes and maps arm64 and optional compat vDSO images into user processes.
- Also creates and maps AArch32 helper pages such as vectors and signal-return trampolines.

## Important APIs/Data Structures
- `struct vdso_abi_info` tracks name, code bounds, page count, and `vm_special_mapping` for each ABI.
- `vdso_info[]`, `aarch64_vdso_map`, and `aarch32_vdso_maps[]` define mapping metadata.
- `vdso_init`, `arch_setup_additional_pages`, `aarch32_alloc_vdso_pages`, and `aarch32_setup_additional_pages` are the key entry points.
- AArch32 support uses `aarch32_vectors_page`, `aarch32_sig_page`, and `mm->context.{vdso,sigpage}`.

## Control Flow
- `__vdso_init` validates the embedded image starts with ELF magic, counts pages, converts the code blob into a page list, and attaches it to the ABI mapping object.
- `__setup_additional_pages` reserves address space, installs the vvar mapping, then maps the vDSO text with executable permissions and optional BTI flags.
- For compat tasks, boot-time init allocates a vDSO page list, a signal-return page, and optionally a kuser-helper vectors page.
- Process setup for AArch32 maps vectors at the fixed ABI address, optionally installs the compat vDSO, and allocates/maps the separate sigreturn page.

## Dependencies
- Depends on embedded blobs from `vdso-wrap.S` and `vdso32-wrap.S`, special-mapping APIs, vvar mapping support, BTI capability checks, and AArch32 signal/kuser helper code.

## Integration Points
- Called during `execve` setup via `arch_setup_additional_pages` or `aarch32_setup_additional_pages`.
- Couples userspace ABI exposure to MM context fields that debuggers and signal code may consult.
- Compat signal handling relies on the sigpage trampoline content prepared here.

## Risks
- ELF validation happens late in boot init, so a broken embedded blob is only caught once the kernel initializes the vDSO.
- Mapping permissions are ABI-sensitive: for example, the compat sigpage intentionally keeps `VM_MAYWRITE` so debuggers can COW it for breakpoints.
- AArch32 support combines fixed-address vectors and random-address sigpage/vDSO mappings, so address-space assumptions differ across components.

## Test/Build Signals
- `arch_initcall(vdso_init)` and `arch_initcall(aarch32_alloc_vdso_pages)` are concrete initialization checkpoints.
- Explicit `BUILD_BUG_ON(VDSO_NR_PAGES != __VDSO_PAGES)` ensures the kernel-side mapping assumptions match the generated headers.
- The file emits clear errors such as `"vDSO is not a valid ELF object!"` on malformed embedded images.
