# Research: sources/linux/arch/arm64/kvm/mmio.c

## Purpose
This file handles guest MMIO emulation at the KVM/arm64 boundary. It provides endian-neutral buffer packing/unpacking helpers, completes read-side emulation after userspace or in-kernel handling, and converts stage-2 aborts on I/O memory into either kernel bus accesses or userspace exits.

## Important APIs/Data Structures
- Buffer helpers: `kvm_mmio_write_buf()`, `kvm_mmio_read_buf()`.
- Completion path: `kvm_handle_mmio_return(struct kvm_vcpu *vcpu)`.
- Abort entrypoint: `io_mem_abort(struct kvm_vcpu *vcpu, phys_addr_t fault_ipa)`.
- Uses `vcpu->run->mmio`, `vcpu->mmio_needed`, and MMIO-related VCPU flags.

## Control Flow
- `io_mem_abort()` first validates the syndrome:
  - invalid syndrome on protected VMs injects a SEA,
  - invalid syndrome can optionally exit as `KVM_EXIT_ARM_NISV`,
  - special `LD64B/ST64B`-class syndromes exit as `KVM_EXIT_ARM_LDST64B`.
- For normal MMIO, it decodes direction/length/register, marshals write data or prepares a read buffer, and tries in-kernel emulation via the KVM MMIO bus.
- If the kernel handles the access, read data is copied into `run->mmio.data` and `kvm_handle_mmio_return()` completes the architectural register update and PC advance.
- If not, the file prepares a `KVM_EXIT_MMIO` so userspace can emulate the access.
- `kvm_handle_mmio_return()` also respects pending external abort injection and performs sign extension plus guest/host endian conversion for reads.

## Dependencies
- Uses KVM emulation helpers from `<asm/kvm_emulate.h>`.
- Uses MMIO tracepoints from `<trace/events/kvm.h>` and local trace wrappers from `"trace.h"`.
- Delegates actual device emulation to `kvm_io_bus_read()` and `kvm_io_bus_write()`.

## Integration Points
- Called from the main guest-abort handler in `mmu.c` when the faulted IPA is outside normal RAM handling.
- Interacts with userspace through `struct kvm_run` exit payloads.
- Protected VM behavior diverges here by refusing some user-assisted recovery paths.

## Risks
- Correct syndrome decoding is essential; the file treats invalid/NISV/LDST64B cases differently.
- Register write-back after reads must preserve sign-extension and register-width semantics exactly.
- MMIO completion deliberately aborts if an external abort is already pending, so callers must tolerate partially prepared MMIO state.

## Test/Build Signals
- Tracepoints (`trace_kvm_mmio`, `trace_kvm_mmio_nisv`) are explicit runtime observability hooks.
- Return values distinguish “completed in kernel”, “exit to userspace”, and “error/inject fault” behavior.
