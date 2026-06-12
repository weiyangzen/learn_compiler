# Research: sources/linux/drivers/infiniband/core/uverbs_marshall.c

## Purpose

`uverbs_marshall.c` converts internal RDMA kernel structures into stable userspace ABI structures. Its focus is address-handle attributes, QP attributes, and SA path records, including compatibility conversion from OPA-specific forms into InfiniBand-style userspace records where needed.

## Important APIs and Data Structures

The exported APIs are `ib_copy_ah_attr_to_user()`, `ib_copy_qp_attr_to_user()`, and `ib_copy_path_rec_to_user()`. The private helper `rdma_ah_conv_opa_to_ib()` converts an OPA address handle into an IB address handle representation, while `__ib_copy_path_rec_to_user()` performs the field-by-field path-record copy.

Important data structures include `rdma_ah_attr`, `ib_uverbs_ah_attr`, `ib_qp_attr`, `ib_uverbs_qp_attr`, `sa_path_rec`, and `ib_user_path_rec`. `OPA_DEFAULT_GID_PREFIX` is used as a fallback subnet prefix when OPA-to-IB address conversion cannot query the port.

## Control Flow

`ib_copy_ah_attr_to_user()` starts by clearing the GRH output. If the source AH is OPA, has a unicast DLID above the permissive LID, and conversion succeeds, it copies from the converted IB-style temporary. It then copies DLID, service level, path bits, static rate, global-route fields, port number, and reserved zeroes.

`ib_copy_qp_attr_to_user()` copies scalar QP state, PSN, QKey, access flags, capability limits, and path attributes. It delegates both primary and alternate AH conversion to `ib_copy_ah_attr_to_user()` and clears reserved bytes.

`ib_copy_path_rec_to_user()` checks whether the source record is OPA. OPA records are converted with `sa_convert_path_opa_to_ib()` into a local `sa_path_rec` before the common field-copy helper writes the user record.

## Dependencies

The file includes `linux/export.h` and `rdma/ib_marshall.h`. It relies on RDMA address helpers, SA path helper accessors, `ib_query_port()`, endian conversion helpers, OPA LID and GID conversion macros, and GRH accessor functions.

## Integration Points

These helpers are used by uverbs command paths and RDMA core code that return QP, AH, or path information to userspace. They sit at an ABI boundary: kernel-private layout and provider-specific details are normalized before user-visible structures are written.

## Risks

The main risks are ABI drift and incomplete protocol conversion. Reserved fields must remain zeroed. OPA-to-IB conversions must preserve enough addressing information for legacy userspace while handling failed port queries safely. Endianness conversions in path records are subtle because SA records and user ABI fields do not all use identical representation.

## Test and Build Signals

Compilation catches structure name and accessor drift. Runtime signals include AH and QP query tests on both InfiniBand and OPA-capable devices, path-query userspace tests, and ABI tests that verify reserved fields are zero and converted LID/GID/path fields match expected wire-visible values.
