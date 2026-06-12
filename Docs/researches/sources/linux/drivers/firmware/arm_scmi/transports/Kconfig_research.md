# Research: sources/linux/drivers/firmware/arm_scmi/transports/Kconfig

## Purpose
This Kconfig file defines selectable SCMI transport drivers and shared capability symbols used by the SCMI core build to ensure at least one transport and the needed transport families are available.

## Important APIs/Data Structures
`ARM_SCMI_HAVE_TRANSPORT` is selected by every concrete transport and signals that SCMI has a backend.

`ARM_SCMI_HAVE_SHMEM` is selected by mailbox, SMC, and OP-TEE because they can use SCMI shared-memory layout.

`ARM_SCMI_HAVE_MSG` is selected by OP-TEE and VirtIO for message-buffer transport helpers.

Concrete transport symbols are `ARM_SCMI_TRANSPORT_MAILBOX`, `ARM_SCMI_TRANSPORT_SMC`, `ARM_SCMI_TRANSPORT_OPTEE`, and `ARM_SCMI_TRANSPORT_VIRTIO`.

Atomic-mode toggles exist for SMC and VirtIO. VirtIO also has `ARM_SCMI_TRANSPORT_VIRTIO_VERSION1_COMPLIANCE`.

## Control Flow
Menu configuration lets users select transports based on subsystem dependencies. Each selected transport chooses common capability symbols that the surrounding SCMI build can use for shared helper inclusion and build-time validation.

## Dependencies
Mailbox depends on `MAILBOX`, SMC on `HAVE_ARM_SMCCC_DISCOVERY`, OP-TEE on `OPTEE`, and VirtIO on `VIRTIO`. Atomic options depend on their parent transport.

## Integration Points
The selected symbols drive `transports/Makefile` object inclusion and shared helper availability in the SCMI core. Help text also defines module names for modular builds.

## Risks
Mailbox and SMC default to `y`, so platforms may build transports that are not used at runtime. Atomic options trade sleeping behavior for busy waiting and must be selected only when clients require atomic SCMI transactions.

## Test/Build Signals
Build matrix coverage should include each transport as built-in, module, and disabled where dependencies allow. SCMI core should fail or warn appropriately when no transport selects `ARM_SCMI_HAVE_TRANSPORT`.
