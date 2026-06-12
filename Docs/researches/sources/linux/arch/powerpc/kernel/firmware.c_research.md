# Research: sources/linux/arch/powerpc/kernel/firmware.c

## Purpose
This file provides a small amount of shared firmware-state plumbing for powerpc, with two main jobs: exporting the global firmware feature bitmask on PPC64 and detecting whether the kernel is running as a KVM guest by inspecting the device tree.

## Important APIs/Data Structures
- `unsigned long powerpc_firmware_features __read_mostly;` is the exported firmware feature bitmask for PPC64 builds.
- `DEFINE_STATIC_KEY_FALSE(kvm_guest);` declares the static branch used elsewhere in the architecture code to cheaply test whether the kernel is a KVM guest.
- `check_kvm_guest()` is the only function in the file. It looks up `/hypervisor` in the OF tree, checks compatibility with `"linux,kvm"`, and enables the static key when appropriate.

## Control Flow
- During core init, `core_initcall(check_kvm_guest)` schedules guest detection before later KVM guest initialization stages.
- `check_kvm_guest()` calls `of_find_node_by_path("/hypervisor")`.
- If the node does not exist, it returns immediately with no guest flag set.
- If the node exists and is compatible with `"linux,kvm"`, it enables the `kvm_guest` static key, then releases the node reference with `of_node_put()` and returns.

## Dependencies
- Relies on OF/device-tree helpers from `<linux/of.h>`.
- Uses firmware feature declarations from `<asm/firmware.h>` and the guest static key declaration from `<asm/kvm_guest.h>`.
- Depends on the static branch infrastructure and export macros in the Linux core headers.

## Integration Points
- Other powerpc code can test the exported `kvm_guest` static key to specialize behavior for guest kernels without repeatedly parsing the device tree.
- `powerpc_firmware_features` is exported for other architecture subsystems that interpret firmware capability bits.
- The `core_initcall` ordering comment indicates an explicit dependency: this detection must run before later KVM guest init logic consumes the result.

## Risks
- Detection is intentionally narrow: it trusts the `/hypervisor` node and the `"linux,kvm"` compatibility string. If firmware/bootloader data is missing or nonstandard, guest mode may be misdetected.
- Because the file is small and globally exported, incorrect initialization order would have architecture-wide effects disproportionate to its size.

## Test/Build Signals
- Build-time coverage is gated by `CONFIG_PPC64`, `CONFIG_PPC_PSERIES`, and/or `CONFIG_KVM_GUEST`.
- Runtime validation is simple: on a KVM guest boot with the expected device-tree node, code paths guarded by `kvm_guest` should activate; on bare metal, they should remain cold.
- The file has no self-contained tests; its primary signal is successful initcall execution and correct downstream static-branch behavior.

