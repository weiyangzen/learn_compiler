# Research: sources/linux/arch/powerpc/kvm/guest-state-buffer.c

## Purpose
Implements the guest-state-buffer abstraction used to serialize, parse, filter, and exchange structured guest state records with the Power hypervisor guest-state hcalls.

## Important APIs/Data Structures
Primary types are `struct kvmppc_gs_buff`, `struct kvmppc_gs_elem`, `struct kvmppc_gs_parser`, `struct kvmppc_gs_bitmap`, and `struct kvmppc_gs_msg`. Core APIs include buffer lifecycle (`kvmppc_gsb_new/free/put`), ID metadata (`kvmppc_gsid_flags/size/mask`), element insertion/parsing (`__kvmppc_gse_put()`, `kvmppc_gse_parse()`), parser lookup (`kvmppc_gsp_insert/lookup()`), bitmap iteration (`kvmppc_gsbm_set/clear/test/next()`), message lifecycle (`kvmppc_gsm_init/new/size/free/fill_info/refresh_info()`), and hypervisor transport (`kvmppc_gsb_send()/recv()`).

## Control Flow
The file first classifies guest-state IDs into ranges and derives their element type, fixed size, and special flags. Serialization appends typed elements into a rounded buffer and increments the big-endian element count in the header. Parsing walks the buffer, validates each element length against the ID definition, and builds an O(1)-ish lookup table keyed through the flatten/unflatten bitmap mapping. Message objects wrap callbacks around inclusion bitmaps so callers can describe a subset of fields, fill a buffer, then refresh local data from a returned buffer. Send/receive finally translate local flags into `H_GUEST_*` flags and call `plpar_guest_set_state/get_state`.

## Dependencies
Depends on `asm/guest-state-buffer.h` for structure and ID definitions, `asm/hvcall.h` for hcall flag constants, and `asm/pgalloc.h` for `__pa`. It also uses standard bitmap helpers and allocation utilities.

## Integration Points
This file is a reusable library for both generic guest-state formatting and concrete callers that want to talk to the hypervisor. The paired KUnit file `test-guest-state-buffer.c` exercises most public APIs, including bitmap iteration, parsing, message callbacks, and hostwide counter requests.

## Risks
The implementation assumes each guest-state ID has a fixed length and maps into a dense flattening scheme; changes to ID ranges must stay synchronized with the flatten/unflatten math. `kvmppc_gsm_refresh_info()` checks `fill_info` instead of `refresh_info` before dispatch, which is a notable API-shape oddity and a potential bug trap for callers with asymmetric callbacks. Transport helpers also assume the backing buffer is physically addressable and correctly sized for the hypervisor contract.

## Test/Build Signals
The file exports most of its API with `EXPORT_SYMBOL_GPL`, showing intended reuse. `test-guest-state-buffer.c` is the direct validation companion and covers creation, element insertion, parsing, bitmaps, message callbacks, and hypervisor-hostwide receive behavior. Build-time signals include successful inclusion of Power hcall and guest-state headers.
