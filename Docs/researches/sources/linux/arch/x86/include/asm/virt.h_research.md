# Research: sources/linux/arch/x86/include/asm/virt.h

## Purpose
This header defines the small x86 virtualization-control interface used to initialize virtualization-specific handling, reference virtualization features, and perform emergency virtualization shutdown on reboot or crash paths.

## Important APIs/data structures
- `cpu_emergency_virt_cb` is a callback type for per-CPU emergency virtualization disable routines.
- When `CONFIG_KVM_X86` is enabled, the header exports `virt_rebooting`, `x86_virt_init()`, `x86_virt_get_ref()`, `x86_virt_put_ref()`, `x86_virt_emergency_disable_virtualization_cpu()`, and callback registration helpers.
- Without KVM x86 support, `x86_virt_init()` becomes a no-op and `x86_virt_emergency_disable_virtualization_cpu()` returns `-ENOENT`.

## Control flow
The interface implies a lifecycle: initialize virtualization handling during boot, acquire and release references for virtualization-related features, and invoke emergency per-CPU disable callbacks when virtualization must be shut down quickly. Compile-time stubs collapse that flow when KVM support is absent.

## Dependencies
- Includes `asm/reboot.h`.
- Depends on `CONFIG_KVM_X86` and on `ENOENT` being visible through surrounding kernel headers in the stub path.

## Integration points
- Reboot and crash-handling code integrates with `virt_rebooting` and the emergency-disable helpers.
- KVM or other x86 virtualization subsystems register callbacks through the callback API.
- Feature-specific code can coordinate lifetime using `x86_virt_get_ref()` and `x86_virt_put_ref()`.

## Risks
- Emergency-disable paths are high-stakes; ordering bugs or missed callbacks could leave virtualization enabled during shutdown-sensitive flows.
- The stubbed non-KVM behavior makes feature calls compile, but callers must handle `-ENOENT` correctly.
- Callback registration implies shared global state; misuse can create teardown races.

## Test/build signals
- Build signal: non-KVM builds should still compile due to the inline stubs.
- Runtime signal: reboot or panic flows on virtualization-enabled systems should successfully execute registered emergency-disable callbacks.
- Reference-management signal: balanced get/put use is required to avoid leaked or prematurely dropped virtualization feature state.
