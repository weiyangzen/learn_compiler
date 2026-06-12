# Research: sources/linux/arch/x86/include/asm/vdso.h

## Purpose
This header defines the core x86 vDSO image descriptor used by the kernel to manage in-memory vDSO blobs for 64-bit, x32, and 32-bit user processes. It exposes the metadata and entry points needed to initialize, map, and repair execution around those images.

## Important APIs/data structures
- `struct vdso_image` is the central data structure. It stores the raw image pointer, image size, alternative-instruction region metadata, exception-table metadata, and symbol offsets for key trampoline entry points such as `__kernel_sigreturn`, `__kernel_rt_sigreturn`, `__kernel_vsyscall`, and landing pads for compat cases.
- `vdso64_image`, `vdsox32_image`, and `vdso32_image` are exported descriptors for the supported ABI variants.
- `init_vdso_image(const struct vdso_image *image)` initializes one image, marked `__init` to emphasize boot-time setup.
- `map_vdso_once(const struct vdso_image *image, unsigned long addr)` maps an image at a requested address.
- `fixup_vdso_exception(struct pt_regs *regs, int trapnr, unsigned long error_code, unsigned long fault_addr)` is the recovery hook for exceptions originating inside the mapped vDSO.

## Control flow
The header itself has no logic, but it describes a lifecycle used elsewhere: initialize image metadata, map the image into a process, then consult the stored symbol offsets and exception table when faults occur in vDSO text. The symbol fields imply that signal-return and vsyscall entry points are located by offset rather than by hardcoded addresses.

## Dependencies
- Includes x86 page-type definitions, generic linkage macros, and init annotations.
- For C code, it includes `linux/mm_types.h` and depends on `struct pt_regs` being visible through surrounding x86 headers.
- The image size contract explicitly depends on `PAGE_SIZE`.

## Integration points
- Process-memory setup code uses the exported `vdso*_image` objects and `map_vdso_once()`.
- Early x86 init code uses `init_vdso_image()` during boot.
- Trap or fault handlers integrate with `fixup_vdso_exception()` to unwind faults triggered inside vDSO code.
- ABI glue for signal return and legacy vsyscall depends on the symbol-offset fields in `struct vdso_image`.

## Risks
- Incorrect symbol offsets would break user-space returns from signals or compat entry stubs in ways that are difficult to debug.
- The image size must remain page-aligned; otherwise mapping assumptions break.
- Exception-table metadata and fixup logic are tightly coupled. Drift between the image contents and descriptor fields could produce unhandled faults in user-visible fast paths.

## Test/build signals
- Build signal: all vDSO image descriptors and helper prototypes must stay consistent with users in x86 vDSO setup code.
- Boot/runtime signal: successful process startup with working vDSO mappings indicates the image metadata is coherent.
- Fault-handling signal: exceptions inside vDSO text must be recoverable through `fixup_vdso_exception()`, especially around trampolines and alternative-patched code.
