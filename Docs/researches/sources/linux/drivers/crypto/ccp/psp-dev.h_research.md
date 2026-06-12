# Research: sources/linux/drivers/crypto/ccp/psp-dev.h

## Purpose
Defines the internal PSP device model, PSP mailbox command IDs, extended request header layout, capability register bitfields, and the small exported API used by other SP/PSP components.

## Important APIs/Data Structures
- `union psp_cap_register` names the feature and security-reporting bits cached from the PSP feature register.
- `struct psp_device` stores the owning SP device, MMIO base, mailbox mutex, child subdevice pointers, SEV IRQ callback state, and cached capabilities.
- `enum psp_cmd` defines mailbox commands including TEE ring init/destroy and the extended command envelope.
- `struct psp_ext_req_buffer_hdr` and `struct psp_ext_request` define the extended mailbox wire format used by DBC and SFS.
- Declares `psp_mailbox_command()`, `psp_extended_mailbox_cmd()`, master-device lookup, and SEV IRQ handler registration helpers.

## Control Flow
- The header captures the main control relationships: the PSP core owns children through opaque `void *..._data` pointers, while selected submodules call back into mailbox helpers or register an IRQ callback for SEV command completion.

## Dependencies
- Depends on `sp-dev.h` for parent SP structures and on Linux PSP/platform-access headers for request and bitfield definitions.
- Encodes direct coupling to SEV, TEE, DBC, and SFS through child pointers and subcommand enumerations.

## Integration Points
- Included by most PSP-related source files in this directory.
- The `psp_device` shape is the shared contract between `psp-dev.c` and all subordinate feature implementations.
- `PSP_SUB_CMD_*` aliases map DBC and SFS operations onto Linux UAPI/platform definitions, keeping child code aligned with firmware command numbers.

## Risks
- Bitfield layout in `union psp_cap_register` is hardware-contract-sensitive; incorrect packing would misreport platform features and sysfs security state.
- The child pointers are untyped `void *`, which keeps layering simple but reduces compile-time protection against cross-feature misuse.

## Test/Build Signals
- This header is a central compile-time nexus: drift in PSP request layouts or feature definitions would break many units at once.
- The presence of both classic and extended mailbox definitions signals two distinct PSP command paths that should remain tested.
