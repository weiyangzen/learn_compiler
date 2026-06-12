# Research: sources/linux/drivers/pmdomain/qcom/cpr.c

## Purpose
This driver implements Qualcomm Core Power Reduction for QCS404 as a generic PM domain provider. It programs the RBCPR hardware, derives voltage and quotient targets from NVMEM fuses and OPP data, and dynamically trims the `vdd-apc` regulator while CPUs change performance states.

## Important APIs/Data Structures
Key structures are `struct cpr_drv`, which owns MMIO, regulator, clocks, genpd state, mutex, and fuse/corner arrays; `struct fuse_corner`, which holds fuse-derived voltage and quotient data; `struct corner`, which represents OPP-level operating corners; `struct cpr_desc`, which captures SoC timing, thresholds, and fuse scaling; and `struct acc_desc`, which describes optional TCSR/ACC register sequences. Public integration points are the generic PM domain callbacks `power_on`, `power_off`, `set_performance_state`, and `attach_dev`.

## Control Flow
`cpr_probe()` matches `qcom,qcs404-cpr`, maps the register block, finds the ACC syscon, gets IRQ and regulator resources, reads fuse revision and fuse cells, initializes fuse corners, registers a threaded IRQ, and exposes one genpd provider. CPU attachment later calls `cpr_pd_attach_dev()`, where OPP count and frequency/fuse-level mappings are known; it allocates runtime corners, computes interpolation and quotient adjustments, configures hardware, finds the boot corner, writes ACC setup, and enables ACC if requested. Performance-state changes disable the CPR loop, set the regulator to the target corner voltage, restore corner-specific CPR registers, and re-enable the loop. IRQ handling reads status, prioritizes UP/DOWN/MIN/MAX/MID events, adjusts regulator voltage by bounded linear-step increments, then saves register state for the current corner.

## Dependencies
The driver depends on MMIO, IRQs, `regulator_set_voltage()`, `clk_get_rate()`, OPP tables with `qcom,opp-fuse-level` and `required-opps`, NVMEM cells named by generated CPR fuse names, a TCSR syscon from `acc-syscon`, debugfs, and generic PM domains. It also relies on QCS404-specific descriptors embedded in this file.

## Integration Points
The CPR node becomes a genpd provider for CPU OPP tables, and the first attached CPU supplies the clock and OPP context used for corner calculation. The regulator named `vdd-apc`, the reference clock named `ref`, NVMEM cells, and ACC syscon must all match the device tree. Debug data is exposed under `debugfs/qcom_cpr/debug_info`.

## Risks
Voltage safety depends on fuse interpretation, regulator linear-step reporting, corner min/max clamps, and correct OPP-to-fuse-level mapping. IRQ sequencing is sensitive: stale status, busy measurements, clamp-timer behavior, and ACK/NACK writes can leave the loop disabled or cause repeated voltage movements. ACC sequencing differs for voltage-up versus voltage-down transitions and can be unsafe if the fuse-corner order is wrong.

## Test/Build Signals
Build requires the Qualcomm PM domain driver configuration and the relevant regulator, NVMEM, OPP, syscon, and debugfs APIs. Runtime signals include successful probe, `driver initialized with <n> OPPs`, valid debugfs register dumps, no regulator voltage errors, CPR interrupts on load changes, and CPU frequency transitions that map to valid genpd performance states.
