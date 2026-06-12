# Research: sources/linux/arch/powerpc/include/asm/guest-state-buffer.h

## Purpose
Defines the serialized guest-state buffer format used by PowerPC KVM/hypervisor interactions. It gives KVM a typed, extensible way to describe guest-wide state, per-vCPU state, vector state, interrupt state, and buffer metadata.

## Important APIs/Data Structures
- Guest-state IDs such as `KVMPPC_GSID_*` partition the namespace into guest-wide, host-wide, meta, register, vector, and interrupt classes.
- `struct kvmppc_gs_header` and `struct kvmppc_gs_elem` describe the wire format.
- `struct kvmppc_gs_buff` tracks allocation metadata, current length, guest/vCPU ownership, and the backing header.
- `struct kvmppc_gs_bitmap`, `struct kvmppc_gs_parser`, and `struct kvmppc_gs_msg` support inclusion masks, parsed lookup tables, and higher-level message behavior.
- Helper APIs cover allocation (`kvmppc_gsb_new/free`), transport (`kvmppc_gsb_send/recv`), parsing (`kvmppc_gse_parse`), typed put/get operations, bitmap iteration, and message initialization.

## Control Flow
- Producers allocate a buffer, reset it, and append typed elements with `kvmppc_gse_put_*()` helpers.
- Transport code sends or receives the serialized buffer using hypervisor-facing helpers.
- Consumers parse the buffer into `kvmppc_gs_parser`, then look up elements by guest-state ID or iterate with the provided macros.
- Message wrappers use `kvmppc_gs_msg_ops` to compute size, fill outgoing buffers, and refresh local state from incoming data.

## Dependencies
- Includes `asm/hvcall.h` and `asm/plpar_wrappers.h`, tying the format to hypervisor services.
- Uses Linux `gfp`, `bitmap`, and endian helpers.
- Physical-address conversion relies on `__pa()`.

## Integration Points
- KVM Book3S/guest-management code is the primary consumer.
- The ID classes mirror architectural registers and partition/process-table metadata, so this header sits between KVM register modeling and hypervisor transport.

## Risks
- The format is length- and endian-sensitive; parser bugs could misinterpret guest state or walk off the buffer.
- ID/class/type mismatches would create silent state skew between host and hypervisor.
- Because the buffer can carry execution-critical register state, malformed updates are high impact.

## Test/Build Signals
- The header contains many inline helpers and iteration macros, so compile-time coverage is broad when guest-state support is enabled.
- Runtime validation should exercise buffer round-trips, typed serialization, parser lookup correctness, and hypervisor send/receive paths.
