# Research: sources/linux/include/dt-bindings/mailbox/qcom-ipcc.h

## Purpose
This header defines Qualcomm IPCC mailbox signal IDs and remote client IDs for device-tree mailbox cells.

## Important APIs/Data Structures
It exports `IPCC_MPROC_SIGNAL_GLINK_QMP`, `IPCC_MPROC_SIGNAL_TZ`, `IPCC_MPROC_SIGNAL_SMP2P`, `IPCC_MPROC_SIGNAL_PING`, `IPCC_CLIENT_AOP`, `IPCC_CLIENT_TZ`, `IPCC_CLIENT_MPSS`, `IPCC_CLIENT_LPASS`, `IPCC_CLIENT_TME`, `IPCC_CLIENT_WPSS`, `IPCC_CLIENT_GPDSP0`, `IPCC_CLIENT_GPDSP1`, among 26 exported constants/macros. `IPCC_MPROC_SIGNAL_*` values identify protocol signals, while `IPCC_CLIENT_*` values identify remote processors and hardware clients such as AOP, TZ, MPSS, LPASS, SLPI, CDSP, PCIe, TME, WPSS, and GPDSP instances.

## Control Flow
The header has no runtime branches. Device-tree preprocessing expands these names into mailbox specifier cells; at probe time the mailbox controller driver parses those cells and client drivers request channels using the resulting IDs.

## Dependencies
It has no include dependencies and provides only mailbox cell constants.

## Integration Points
Qualcomm DTS mailbox users combine an IPCC client ID and signal ID in mbox specifiers consumed by the `qcom-ipcc` mailbox controller and higher-level remoteproc, GLINK, SMP2P, and subsystem drivers.

## Risks
Client IDs are sparse and not all numbers are assigned. Treating them as dense indexes or mixing signal and client cells can route notifications to the wrong remote processor.

## Test/Build Signals
Useful build signals are dtc preprocessing and `make dtbs_check` for SoC/board DTS files that include this header. Runtime signals are mailbox controller probe success, successful channel requests by client drivers, and observed interprocessor or command-queue notifications under real workload.
