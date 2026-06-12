# Research: sources/linux/drivers/cxl/security.c

## Purpose

This file translates libnvdimm security operations into CXL mailbox commands for persistent-memory-capable memdevs. It exposes passphrase management, freeze, unlock, erase, and security-state queries through a `struct nvdimm_security_ops` implementation.

## Important APIs/Data Structures

- `cxl_pmem_get_security_flags()` queries `CXL_MBOX_OP_GET_SECURITY_STATE` and maps device bits into libnvdimm security flags.
- `cxl_pmem_security_change_key()`, `cxl_pmem_security_disable*()`, `cxl_pmem_security_freeze()`, `cxl_pmem_security_unlock()`, and `cxl_pmem_security_passphrase_erase()` are the operation implementations.
- The file builds the exported `const struct nvdimm_security_ops *cxl_security_ops` used when CXL nvdimms are created.

## Control Flow

- When libnvdimm asks for security status, `cxl_pmem_get_security_flags()` issues a mailbox command, caches the returned raw state in `mds->security.state`, and converts the result into the expected master or user passphrase flags.
- Mutating operations construct the appropriate mailbox payload (`cxl_set_pass`, `cxl_disable_pass`, or `cxl_pass_erase`) and submit it through `cxl_internal_send_cmd()`.
- The file itself does not register devices; it is invoked indirectly once `pmem.c` creates nvdimm instances with `cxl_security_ops`.

## Dependencies

- Libnvdimm security interfaces and passphrase types.
- CXL mailbox payload definitions from `cxlmem.h`.
- Shared memdev and mailbox state from `cxl.h` and `cxlmem.h`.

## Integration Points

- `pmem.c` passes `cxl_security_ops` into `__nvdimm_create()`, making these callbacks visible to ndctl/libnvdimm userspace.
- `pci.c` and the generic mailbox transport provide the underlying command execution.

## Risks

- The file assumes mailbox return success implies a meaningful security-state transition; transport-level success with device-level failure would still need correct return-code handling from the lower layers.
- User and master passphrase flows have similar but not identical semantics, so bit-mapping mistakes would surface as unsafe policy exposure to userspace.

## Test/Build Signals

- Build signal: `pmem.c` and libnvdimm must link against the exported `cxl_security_ops`.
- Runtime signal: ndctl security queries, unlocks, freezes, passphrase changes, and secure-erase operations succeeding against CXL PMEM devices validate the mailbox translation layer.

