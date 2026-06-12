# Research: sources/linux/drivers/virt/acrn/Kconfig

## Purpose
This Kconfig file defines the ACRN Hypervisor Service Module option.

## Important APIs/Data Structures
The single symbol is `ACRN_HSM`, a tristate named "ACRN Hypervisor Service Module". It depends on `ACRN_GUEST` and selects `EVENTFD`.

## Control Flow
When `ACRN_GUEST` is enabled, the user may build HSM as built-in or module. The help text states that HSM runs only in a privileged ACRN Service VM and is not needed for normal ACRN User VMs.

## Dependencies
The direct dependencies are ACRN guest support and eventfd support. Runtime code also checks that the hypervisor is ACRN and that the current VM has the privileged feature bit.

## Integration Points
`CONFIG_ACRN_HSM` controls traversal of `drivers/virt/acrn/` from the parent Makefile and object composition in the ACRN Makefile.

## Risks
Enabling this outside a Service VM produces runtime refusal rather than useful functionality. Selecting `EVENTFD` is required for ioeventfd/irqfd integration.

## Test/Build Signals
Build signals are tristate coverage for built-in and module forms. Runtime signal is successful `/dev/acrn_hsm` registration only under a privileged ACRN Service VM.
