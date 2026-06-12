# Research: sources/linux/include/linux/irqchip/arm-vgic-info.h

## Purpose
This header defines information exported by ARM GIC irqchip code to KVM's virtual GIC support.

## Important APIs and Data Structures
`enum gic_type` identifies GICv2 and GICv3. `struct gic_kvm_info` carries type, virtual control/cpu MMIO resources, vCPU resource, maintenance IRQ, v3 maintenance IRQ mode, and virtual CPU interface alignment. `vgic_set_kvm_info()` publishes the data when `CONFIG_KVM` is enabled and is a stub otherwise.

## Control Flow
The physical GIC driver populates `gic_kvm_info` during initialization and calls `vgic_set_kvm_info()`. KVM later uses the published resources to initialize virtual interrupt controller support.

## Dependencies
The header depends on resource descriptors and KVM configuration.

## Integration Points
It bridges irqchip initialization and ARM KVM VGIC setup.

## Risks
Incorrect resource ranges or maintenance IRQ values break guest interrupt injection or maintenance handling. Stub behavior under non-KVM builds must be acceptable to callers.

## Test/Build Signals
Builds should cover KVM enabled and disabled. Runtime tests should boot guests using VGICv2/VGICv3 and verify maintenance IRQ handling and virtual CPU interface mapping.
