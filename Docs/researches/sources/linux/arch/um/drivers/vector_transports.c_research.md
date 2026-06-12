# Research: sources/linux/arch/um/drivers/vector_transports.c

## Purpose
Transport-specific encapsulation and validation layer for UML vector networking. It constructs GRE, L2TPv3, raw/virtio, tap, hybrid, and BESS transport metadata and supplies header form/verify callbacks back to the vector core.

## Important APIs/data structures
Key structures are `uml_gre_data` and `uml_l2tpv3_data`. Important routines are `build_gre_transport_data`, `build_l2tpv3_transport_data`, `build_raw_transport_data`, `build_hybrid_transport_data`, `build_tap_transport_data`, `build_bess_transport_data`, and the shared `build_transport_data` dispatcher, plus header callbacks like `gre_form_header`, `l2tpv3_verify_header`, and `raw_verify_header`.

## Control flow
At device open, `vector_kern.c` calls `build_transport_data(vp)`. This file inspects parsed key-value arguments, allocates a transport-specific data block, sets header sizes and callback pointers on `struct vector_private`, and then lets RX/TX paths use those callbacks per packet.

## Dependencies
Depends on `vector_kern.h`, `vector_user.h`, virtio-net headers, and network encapsulation constants.

## Integration points
This file is the specialization layer underneath the generic queueing and NAPI logic in `vector_kern.c`.

## Risks
Encapsulation parsing is transport-specific and error-prone. Header-size, checksum, key/cookie, or sequence-counter mistakes can lead to silent packet drops or misclassification in the generic RX path.

## Test/build signals
Signals are successful transport-data construction for the chosen `transport=` argument and working packet exchange with correct header verification and optional checksum-offload reporting.
