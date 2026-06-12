# Research: sources/linux/drivers/power/sequencing/pwrseq-thead-gpu.c

## Purpose

This file implements an auxiliary-bus power sequencing provider for the Imagination BXM-4-64 GPU on the T-HEAD TH1520 SoC. It exposes one pwrseq target named `gpu-power`, coordinates the parent PM-domain reset named `gpu-clkgen`, and lazily acquires the GPU consumer's clocks and reset when a matching GPU device asks for the sequence.

## Important APIs/Data Structures

- `struct pwrseq_thead_gpu_ctx` stores the registered `pwrseq_device`, parent `clkgen_reset`, parent AON node, and the matched consumer node/resources.
- `pwrseq_thead_gpu_unit` and `pwrseq_thead_gpu_target` define the provider-facing pwrseq unit and the consumer-facing target name.
- `pwrseq_thead_gpu_match()` is the key binding callback. It checks `thead,th1520-gpu`, verifies the consumer's `power-domains` phandle points to the parent's AON node and `TH1520_GPU_PD`, then acquires `core` and `sys` clocks plus the shared GPU reset from the consumer device.
- `pwrseq_thead_gpu_enable()` and `pwrseq_thead_gpu_disable()` implement the runtime power order.
- The module is an `auxiliary_driver` matched by `th1520_pm_domains.pwrseq-gpu`.

## Control Flow

Probe allocates context, records the parent AON node, obtains the exclusive `gpu-clkgen` reset from the parent device, and registers a pwrseq provider with the match callback and target list. Matching is lazy: the first compatible GPU consumer that references the right power domain causes the provider to allocate a two-entry clock bulk, get `core`/`sys` clocks, get the shared consumer reset, and retain the consumer node. Later matches are accepted only for that same node.

Enable first prepares/enables the GPU clocks, deasserts the parent clkgen reset, waits one microsecond for the documented 32-cycle delay, and deasserts the GPU reset. Error paths assert the clkgen reset and disable clocks in reverse order. Disable asserts the GPU reset, asserts the clkgen reset, disables clocks, and returns the first reset error seen.

Remove releases the consumer reset, clock bulk, allocated clock array, and retained OF node.

## Dependencies

The driver depends on the auxiliary bus, reset framework, common clock framework, OF helpers, Linux pwrseq provider API, and the TH1520 power-domain binding constants. It also depends on the parent auxiliary device having a valid OF node and an exclusive reset named `gpu-clkgen`, while the GPU consumer must expose clock IDs `core` and `sys`.

## Integration Points

The provider integrates with the TH1520 PM-domain driver through the auxiliary device name `th1520_pm_domains.pwrseq-gpu`. It integrates with GPU consumers through the pwrseq target name `gpu-power` and through device tree checks against `thead,th1520-gpu` plus the AON `TH1520_GPU_PD` power-domain specifier. Consumer clocks and reset are owned through standard clock/reset APIs rather than through pwrseq-specific descriptors.

## Risks

The provider supports only one consumer node; a second compatible GPU node referencing the same domain will be rejected after the first match. Resource acquisition is performed in `match()`, so failures there can surface as match errors rather than probe errors. The code assumes the GPU reset can be shared and the parent clkgen reset can be exclusive. The one-microsecond delay is derived from a worst-case interpretation of 32 clock cycles; if hardware sequencing requirements are more complex than that, the driver has no dynamic timing input.

## Test/Build Signals

Build coverage comes from compiling this source with the pwrseq provider and auxiliary-bus dependencies enabled in the kernel tree. Runtime validation should show successful auxiliary probe, successful pwrseq registration, a match only for `thead,th1520-gpu` using `TH1520_GPU_PD`, and reversible enable/disable sequencing with no clock or reset leaks on removal. Useful failure signals are `dev_err_probe()` messages for the parent reset or provider registration and `-ENODEV` from enable/disable before a consumer has matched.
