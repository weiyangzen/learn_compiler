# Research: sources/linux/include/uapi/rdma/ib_user_mad.h

## Purpose
Defines the InfiniBand userspace MAD ABI for registering management agents and exchanging Management Datagrams through `/dev/infiniband/umad*`-style devices.

## Important APIs/Data Structures
- `IB_USER_MAD_ABI_VERSION` version-tags the MAD ABI.
- `struct ib_user_mad_hdr_old`, `ib_user_mad_hdr`, and `ib_user_mad` describe MAD send/receive headers and payload storage.
- `struct ib_user_mad_reg_req` and `ib_user_mad_reg_req2` define agent registration, method masks, QP/type selection, OUI/RMPP flags, and extended registration fields.
- `IB_USER_MAD_REG_FLAGS_CAP` and registration flag enums expose optional RMPP behavior.

## Control Flow
- User space registers an agent with a MAD ioctl, then reads/writes MAD records containing header metadata plus packet data.
- Registration selects management class/version and allowed methods; the kernel filters incoming MADs and fills receive header fields.
- The newer registration request extends the original without changing the old header layout.

## Dependencies
- Includes `<linux/types.h>` and `<rdma/rdma_user_ioctl.h>` for ioctl integration.

## Integration Points
- Used by subnet management, diagnostics, and vendor management tools that need UMAD access.
- Ioctl numbers for registering/unregistering agents are defined in `rdma_user_ioctl.h` and use these structures.

## Risks
- The declarations are UAPI: field order, field size, padding, ioctl numbers, enum values, and namespace offsets are ABI and must not be changed casually.
- User space and kernel code may be built for different word sizes, so pointer-like values must stay in fixed-width or aligned integer fields where the header already uses that pattern.
- Method masks use an aligned long representation, so cross-architecture layout compatibility is sensitive.
- Management traffic can affect fabric control-plane behavior; incorrect registration filters may miss or intercept important MADs.

## Test/Build Signals
- Build signal is successful UMAD tooling compilation.
- Runtime signals are successful agent registration, matching incoming MADs, and correct send/receive status fields.

