# Research: sources/linux/drivers/scsi/ibmvscsi_tgt/Makefile

## Purpose

This Makefile defines the kernel build rule for the IBM virtual SCSI target module. It builds the `ibmvscsis` module when `CONFIG_SCSI_IBMVSCSIS` is enabled and links the target implementation with its local SRP helper library.

## Important APIs and Data Structures

- `obj-$(CONFIG_SCSI_IBMVSCSIS) += ibmvscsis.o` makes module inclusion conditional on the kernel configuration symbol.
- `ibmvscsis-y := libsrp.o ibmvscsi_tgt.o` declares the module's composite objects.

## Control Flow

Kbuild evaluates the configuration symbol and, if enabled, compiles `libsrp.c` and `ibmvscsi_tgt.c` into object files before linking them into `ibmvscsis.o`. There is no runtime control flow in this file, but object order ensures the shared helper code is part of the same module as the target driver.

## Dependencies

The Makefile depends on Kbuild conventions for composite objects and on `CONFIG_SCSI_IBMVSCSIS` being defined by the broader kernel configuration. The linked objects themselves depend on target core, SRP, VIO, and Power hypervisor interfaces.

## Integration Points

This file integrates the target-side IBM virtual SCSI implementation into the Linux kernel build. It establishes that `libsrp.c` is not an independent module in this tree; its exported-looking functions are linked directly into `ibmvscsis`.

## Risks

- If `libsrp.o` is omitted or split incorrectly, `ibmvscsi_tgt.o` will fail to link because it calls `srp_target_alloc()`, `srp_target_free()`, `srp_iu_get()`, `srp_iu_put()`, `srp_transfer_data()`, and descriptor helpers.
- The Makefile offers no per-object conditionality, so target builds always include both the fabric driver and SRP helper implementation.

## Test and Build Signals

- A successful kernel or module build with `CONFIG_SCSI_IBMVSCSIS=m` should produce `ibmvscsis.ko`.
- Build failures would likely appear as unresolved SRP helper symbols, missing target-core APIs, or unavailable Power/VIO hypervisor interfaces for incompatible architectures/configurations.
