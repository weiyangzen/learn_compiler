# Research: sources/linux/tools/arch/s390/include/uapi/asm/kvm.h

## Purpose
This UAPI header defines the s390-specific KVM userspace ABI. It covers storage keys, CMMA migration, memory operations, PSW and interrupt injection, protected virtualization commands, zPCI operations, floating interrupt controller controls, VM attributes, CPU model/facility data, register sets, debug state, sync-regs layout, and one-reg IDs.

## Important APIs/Data Structures
- Memory and migration structs include `kvm_s390_skeys`, `kvm_s390_cmma_log`, and `kvm_s390_mem_op`.
- Interrupt ABI includes `kvm_s390_psw`, interrupt type constants, `kvm_s390_interrupt`, detailed IO/ext/program/prefix/emergency/stop/machine-check info structs, `kvm_s390_irq`, and `kvm_s390_irq_state`.
- Protected virtualization uses `kvm_s390_pv_sec_parm`, `kvm_s390_pv_unp`, dump/info enums and structs, `enum pv_cmd_id`, and `struct kvm_pv_cmd`.
- zPCI and FLIC structures include `kvm_s390_zpci_op`, `kvm_s390_io_adapter`, AIS requests, and adapter map/unmap requests.
- VM attributes cover memory controls, TOD, crypto, CPU model, migration, topology, facilities, subfunctions, and ultravisor feature bits.
- Register structs include `kvm_regs`, `kvm_sregs`, `kvm_fpu`, debug structs, and the large `kvm_sync_regs` used in `kvm_run`.
- `KVM_SYNC_*` flags define which parts of `kvm_sync_regs` are valid.

## Control Flow
There is no executable control flow in the header. Userspace passes these structs through KVM ioctls and selects behavior with type, op, flag, attribute-group, and command constants. The valid-fields mask composes sync fields so userspace and kernel agree which `kvm_run` register blocks are meaningful.

## Dependencies
It includes `<linux/types.h>` and relies on generic KVM constants and `__user` annotations from consuming KVM headers.

## Integration Points
s390 VMMs, migration tooling, protected virtualization management, zPCI passthrough, interrupt-controller emulation, and KVM selftests all consume this ABI.

## Risks
Structure layout and reserved padding are ABI. Many fields have strict alignment or fixed-size buffer expectations, especially `kvm_sync_regs`, facility arrays, and protected virtualization data. Misusing memory-operation flags can inject or suppress guest exceptions incorrectly.

## Test/Build Signals
Signals include KVM selftests for s390 register sync, memory operations, CMMA migration, protected virtualization commands, FLIC state, and successful VMM builds against this header.
