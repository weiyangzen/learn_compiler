# Research: sources/linux/fs/vboxsf/Kconfig

## Purpose
This Kconfig file declares `CONFIG_VBOXSF_FS`, the VirtualBox guest shared-folder filesystem option. It makes the Linux guest-side driver selectable as built-in or module and describes its role: mounting host-exported VirtualBox shared folders inside a Linux guest.

## Important APIs/data structures
There are no C APIs here, but the config symbol controls compilation of the vboxsf object defined by the local Makefile. The option is `tristate`, so dependent code must support disabled, built-in, and module builds. It selects `NLS`, enabling filename charset conversion support used by the vboxsf mount option path.

## Control flow
Kconfig evaluation exposes the prompt only when dependencies are satisfied. If selected as `y` or `m`, the build system descends into the vboxsf Makefile and compiles the driver objects. The help text documents the user-facing reason to enable the option.

## Dependencies
The option depends on `(ARM64 || X86) && VBOXGUEST`. This matches the driver's reliance on the VirtualBox guest device/HGCM services and the code comment in directory iteration that assumes supported VirtualBox guest architectures. `select NLS` provides charset conversion infrastructure used by `super.c` and `utils.c`.

## Integration points
The symbol feeds `obj-$(CONFIG_VBOXSF_FS)` in `Makefile`. It also interacts with the broader VirtualBox guest driver config, because `vboxsf_wrappers.c` calls `vbg_get_gdev()` and HGCM helpers supplied by the guest infrastructure.

## Risks
Dependency mismatches would produce either build failures or a selectable filesystem without the required guest transport. Since the driver uses NLS conditionally at runtime, failing to select `NLS` would break non-UTF8 mount option support. The architecture restriction should remain aligned with any assumptions in protocol structures and unaligned directory parsing.

## Test/build signals
Build signals are `CONFIG_VBOXSF_FS=n`, `m`, and `y` on supported architectures with `CONFIG_VBOXGUEST`. Negative build coverage should confirm the symbol is unavailable without VBOXGUEST or outside ARM64/X86. Runtime smoke coverage requires a VirtualBox guest with a configured shared folder.
