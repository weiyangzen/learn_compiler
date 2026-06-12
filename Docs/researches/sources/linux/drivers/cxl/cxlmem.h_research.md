# Research: sources/linux/drivers/cxl/cxlmem.h

## Purpose

This header defines the Type-3 CXL memory-device contract used by the PCI transport, memory-expander driver, PMEM glue, poison handling, event logging, firmware update support, and security flows. It is the main shared description of a CXL memdev’s software state and mailbox command vocabulary.

## Important APIs/Data Structures

- `struct cxl_memdev` models the device published on the CXL bus, including the character device, endpoint attachment, optional nvdimm bridge, and detach work.
- `struct cxl_memdev_state` extends `struct cxl_dev_state` with label storage size, partition capacities, event state, poison state, security state, firmware state, and MCE notifier state.
- Supporting state containers such as `struct cxl_event_state`, `struct cxl_poison_state`, `struct cxl_security_state`, and `struct cxl_fw_state` divide mailbox-driven features by responsibility.
- `enum cxl_opcode` and the many mailbox payload structs (`cxl_mbox_identify`, `cxl_mbox_get_lsa`, `cxl_mbox_poison_out`, `cxl_set_pass`, and others) define the command surface used by `pci.c`, `pmem.c`, and `security.c`.
- Helpers such as `devm_cxl_add_memdev()`, `cxl_dpa_setup()`, `cxl_internal_send_cmd()`, `cxl_await_media_ready()`, `cxl_enumerate_cmds()`, `cxl_mem_dpa_fetch()`, `cxl_poison_state_init()`, and `cxl_mem_sanitize()` are the key entry points for the implementation files.

## Control Flow

This header describes the feature pipeline used by the CXL mem stack. `pci.c` creates `struct cxl_memdev_state`, initializes mailbox transport, enumerates supported commands, identifies the device, fetches DPA and event capabilities, then `mem.c`, `pmem.c`, and `security.c` consume the declared structures and mailbox formats to expose topology, PMEM, poison, sanitize, and passphrase management.

## Dependencies

- Kernel PCI, cdev, UUID, NUMA, and mutex infrastructure.
- CXL mailbox and event headers from `<cxl/mailbox.h>` and `<cxl/event.h>`.
- Shared topology declarations from `cxl.h`.

## Integration Points

- `pci.c` is the main transport implementation for the mailbox and event/IRQ plumbing described here.
- `mem.c` exposes the `struct cxl_memdev` as a bound CXL device and gates features like poison listing.
- `pmem.c` consumes label-storage, partition, dirty-shutdown, and nvdimm-related pieces.
- `security.c` translates libnvdimm security operations into the mailbox command structures defined here.

## Risks

- Mailbox payload sizes and return-code mappings are spec-sensitive; stale structure definitions can break management commands silently.
- State is split across transport, topology, and libnvdimm integrations, so lifetime errors around `cxl_memdev`, `cxl_memdev_state`, and endpoint attachment are high impact.
- Poison and sanitize flows are serialized and asynchronous; incorrect locking or status interpretation can cause incomplete error handling or false completion.

## Test/Build Signals

- Build signal: `pci.c`, `mem.c`, `pmem.c`, and `security.c` must compile against these declarations without structure mismatches.
- Runtime signal: successful mailbox identify, partition discovery, poison operations, security operations, and firmware-management paths indicate the command and state definitions are aligned with the transport implementation.

