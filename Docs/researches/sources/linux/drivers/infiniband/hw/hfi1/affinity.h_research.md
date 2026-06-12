# Research: sources/linux/drivers/infiniband/hw/hfi1/affinity.h

## Purpose

`affinity.h` declares the HFI1 CPU-affinity types and entry points shared between affinity management and the rest of the HFI1 driver. It defines interrupt type identifiers, affinity policy flags, CPU mask accounting structures, per-node affinity state, the global affinity list, and public setup/teardown and lookup functions.

## Important APIs and Data Structures

- `enum irq_type` classifies MSI-X entries as SDMA, receive context, netdev context, general, or other.
- `enum affinity_flags` names affinity policy modes: automatic, NUMA-local, device-local, and IRQ-local.
- `struct cpu_mask_set` stores an allowed CPU mask, used CPU mask, and generation counter for controlled reuse.
- `struct hfi1_affinity_node` stores one NUMA node's interrupt and completion-vector CPU masks and per-CPU completion-vector counters.
- `struct hfi1_affinity_node_list` stores the global list, non-hyperthread real CPU mask, process CPU mask set, topology counts, and mutex.
- Public functions cover global initialization/destruction, per-device affinity initialization/cleanup, IRQ affinity assignment/release, process CPU recommendation/release, and completion-vector mapping setup/cleanup/lookup.

## Control Flow

The header establishes the lifecycle used by `affinity.c`: initialize global node state, initialize per-device affinity, assign IRQ affinities during MSI-X setup, create completion-vector mappings, optionally recommend process affinity, then release those resources during teardown. The declared `node_affinity` global is shared across these phases.

## Dependencies

The header includes `hfi.h` for HFI1 device and RDMA transport types. It uses kernel cpumask, list, mutex, percpu, and integer types through the included HFI1/kernel headers.

## Integration Points

MSI-X management consumes `enum irq_type` and the IRQ affinity functions. Device initialization and removal consume per-device affinity functions. Receive context/user open paths can consume process affinity functions. RDMA completion-vector logic consumes mapping setup and lookup.

## Risks

- Because `node_affinity` is extern and mutable, all users must honor the locking discipline implemented in `affinity.c`.
- `enum irq_type` order must remain aligned with the local `irq_type_names` array in `affinity.c`.
- `struct hfi1_affinity_node` embeds cpumasks directly, so size and stack/storage assumptions depend on `NR_CPUS`.
- Adding an affinity policy flag without implementation can create misleading API surface.

## Test and Build Signals

- Build signal: all users must include this header consistently with the definitions in `affinity.c`; enum or struct drift will produce compile errors or incorrect log labels.
- Runtime tests should verify that each IRQ type maps through the expected public function path and that cleanup functions can be called after partial initialization.
- Static checks should flag direct mutation of `node_affinity` outside the intended locked helpers.
