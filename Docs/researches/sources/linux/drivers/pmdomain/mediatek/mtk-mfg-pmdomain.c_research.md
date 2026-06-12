# Research: sources/linux/drivers/pmdomain/mediatek/mtk-mfg-pmdomain.c

## Purpose
This driver exposes MediaTek MFlexGraphics/GPUEB GPU power and performance management as a generic PM domain, OPP provider, clock provider, and small nvmem provider. It currently matches `mediatek,mt8196-gpufreq`.

## Important APIs/Data Structures
Important ABI structures are `enum mtk_mfg_ipi_cmd`, packed `struct mtk_mfg_ipi_msg`, packed `struct mtk_mfg_ipi_sleep_msg`, and packed `struct mtk_mfg_opp_entry`; comments explicitly warn that firmware ABI layout and numbering must not change. `struct mtk_mfg` owns genpd state, clocks, regulators, MMIO regions, shared memory, OPP arrays, mailboxes, and variant data. `struct mtk_mfg_variant` describes per-SoC clock/regulator names, turbo OPP boundary, and optional init hook.

## Control Flow
Probe maps GPR/RPC registers, gets EB/GPU clocks and regulators, maps reserved shared memory, runs variant init, initializes genpd, mailboxes, and powers on MFG. It initializes GPUEB shared memory through IPI, reads firmware OPP tables, registers two no-cache clocks (`gpu-core`, `gpu-stack`), registers an nvmem cell (`shader-present`), and adds the simple genpd provider. Runtime power-on enables regulators/clocks, wakes EB, reads IPI magic, sends power-control enable, and applies any deferred performance state. Power-off sends power-control disable, asks EB to sleep, then disables clocks and regulators.

## Dependencies
The driver depends on common clock, regulator bulk APIs, mailbox channels named `gpufreq` and `sleep`, reserved memory, MMIO resources, genpd, OPP core, nvmem, and GPUEB firmware implementing the shared-memory and IPI ABI. Kconfig selects mailbox and genpd and implies GPUEB mailbox support.

## Integration Points
Genpd consumers attach through the OF node. `attach_dev` dynamically adds firmware-provided OPPs to consumer devices, and `detach_dev` removes them. Clock consumers can query current GPU and stack rates from shared memory. Nvmem consumers can read the shader-present cell. Mailbox and reserved-memory DT bindings are central integration contracts.

## Risks
Firmware ABI drift is the largest risk: message packing, command numbering, magic values, and shared-memory offsets must match GPUEB. Probe powers hardware on to read OPP data; failure paths must correctly free mailboxes and remove genpd. OPP merging skips duplicate frequencies and uses stack/GPU minimums, which can affect devfreq expectations. The nvmem read bounds check rejects `offset + bytes >= size`, so exact-end reads are invalid by design here.

## Test/Build Signals
Build with `CONFIG_MTK_MFG_PM_DOMAIN`, common-clk, mailbox, regulator, OPP, and nvmem enabled. Runtime signals are successful GPUEB wake, shared-memory magic `GPUEB_MEM_MAGIC`, sane OPP counts below `MAX_OPP_NUM`, registered `gpu-core`/`gpu-stack` clocks, registered genpd provider, and no EB timeout or IPI protocol errors.
