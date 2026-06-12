# Research: sources/linux/include/dt-bindings/mailbox/tegra186-hsp.h

## Purpose
This header defines NVIDIA Tegra186 HSP mailbox type, doorbell master, and shared-mailbox direction constants.

## Important APIs/Data Structures
It exports `TEGRA_HSP_MBOX_TYPE_DB`, `TEGRA_HSP_MBOX_TYPE_SM`, `TEGRA_HSP_MBOX_TYPE_SS`, `TEGRA_HSP_MBOX_TYPE_AS`, `TEGRA_HSP_MBOX_TYPE_SM_128BIT`, `TEGRA_HSP_DB_MASTER_CCPLEX`, `TEGRA_HSP_DB_MASTER_BPMP`, `TEGRA_HSP_SM_MASK`, `TEGRA_HSP_SM_FLAG_RX`, `TEGRA_HSP_SM_FLAG_TX`, `TEGRA_HSP_SM_RX(x)`, `TEGRA_HSP_SM_TX(x)`. Mailbox type values select doorbell/shared mailbox/semaphore resources, `TEGRA_HSP_MBOX_TYPE_SM_128BIT` augments shared mailbox size, doorbell master IDs identify CCPLEX and BPMP, and `TEGRA_HSP_SM_RX(x)`/`TEGRA_HSP_SM_TX(x)` encode direction in the high bit.

## Control Flow
The header has no runtime branches. Device-tree preprocessing expands these names into mailbox specifier cells; at probe time the mailbox controller driver parses those cells and client drivers request channels using the resulting IDs.

## Dependencies
It has no include dependencies and uses pure bit-mask macros.

## Integration Points
Tegra DTS mailbox specifiers use these constants to wire BPMP, CCPLEX, and other firmware/client channels through the HSP mailbox controller.

## Risks
Shared mailboxes are unidirectional; using `TX` where the peer expects `RX`, or omitting the 128-bit type flag for a wide mailbox, breaks communication while still producing syntactically valid device trees.

## Test/Build Signals
Useful build signals are dtc preprocessing and `make dtbs_check` for SoC/board DTS files that include this header. Runtime signals are mailbox controller probe success, successful channel requests by client drivers, and observed interprocessor or command-queue notifications under real workload.
