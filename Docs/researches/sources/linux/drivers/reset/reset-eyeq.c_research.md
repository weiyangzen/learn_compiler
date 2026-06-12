# Research: sources/linux/drivers/reset/reset-eyeq.c

## Purpose
This file implements the Mobileye EyeQ reset driver for EyeQ5, EyeQ6L, EyeQ6Lplus, and EyeQ6H OLB reset domains. It supports multiple domain types with different register layouts, status semantics, and busy-wait timing.

## Important APIs/data structures
`enum eqr_domain_type` identifies SARCR, ACRP, PCIe, and EyeQ6H SARCR behaviors. `struct eqr_domain_descriptor` describes each domain type, valid reset mask, and register offset. `struct eqr_match_data` groups domains per OLB compatible. `struct eqr_private` stores per-domain mutexes, MMIO base, match data, and `reset_controller_dev`.

## Control flow
Auxiliary probe matches the reused OF node against `eqr_match_table`, receives the OLB base through platform data, initializes per-domain mutexes, selects one-cell or two-cell OF translation based on domain count, computes exposed reset count from valid masks, and registers the controller. Assert/deassert decode the packed reset ID, update domain-specific request registers, and call `eqr_busy_wait_locked()` where required. Status uses domain-specific status bits.

## Dependencies
The driver depends on auxiliary bus, OF matching, MMIO accessors, bitfield helpers, polling helpers, mutexes, and the reset-controller framework.

## Integration points
Auxiliary IDs include `clk_eyeq.reset`, `clk_eyeq.reset_west`, `clk_eyeq.reset_east`, and `clk_eyeq.reset_acc`. OF compatibles include `mobileye,eyeq5-olb`, `mobileye,eyeq6l-olb`, `mobileye,eyeq6lplus-olb`, and EyeQ6H west/east/acc OLB nodes.

## Risks
Reset ID packing uses low bits for domain and higher bits for offset, so xlate validation is essential. Some domains have long busy waits for LBIST-related transitions. EyeQ6H SARCR must keep reset and clock requests synchronized. PCIe domain operations do not busy-wait.

## Test/build signals
Built by `CONFIG_RESET_EYEQ`, which selects `AUXILIARY_BUS`. Runtime success requires the parent clock/OLB code to create auxiliary devices with valid platform MMIO bases and reused OF nodes.
