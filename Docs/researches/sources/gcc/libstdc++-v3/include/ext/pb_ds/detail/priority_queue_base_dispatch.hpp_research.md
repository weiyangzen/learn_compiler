# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/priority_queue_base_dispatch.hpp
## Purpose
Provides tag-based type dispatch from a generic PBDS priority-queue configuration to the concrete heap implementation class.

## Important APIs/Data Structures
Specializations of `container_base_dispatch<_VTp, Cmp_Fn, _Alloc, Tag, null_type>` map `pairing_heap_tag`, `binomial_heap_tag`, `rc_binomial_heap_tag`, `binary_heap_tag`, and `thin_heap_tag` to their corresponding concrete types.
The file also temporarily defines debug helper macros around the included heap headers.

## Control Flow
This is purely compile-time dispatch. Template specialization selects the `type` alias that higher-level PBDS code instantiates for a given priority-queue tag.

## Dependencies
Depends on the concrete heap implementation headers it includes, especially the pairing heap in the listed subset, plus the tag and dispatcher declarations provided elsewhere in PBDS.

## Integration Points
This is the integration seam between generic priority-queue frontends and specific heap backends. In the listed subset it is the file that makes `pairing_heap_.hpp` reachable through ordinary PBDS `priority_queue` use.

## Risks
Low runtime risk because there is no runtime logic. The main maintenance risk is incomplete or mismatched specialization when a new heap tag is added or an existing heap class signature changes.

## Test/Build Signals
Signals are successful template resolution for each heap tag and correct backend selection when compiling generic PBDS priority queues.
