# Research: sources/linux/drivers/net/ethernet/hisilicon/hns3/hns3pf/hclge_debugfs.c

## Purpose

`hclge_debugfs.c` implements the PF-side read functions used by HNS3 debugfs commands. It exposes formatted diagnostics for TM/DCB, QoS, MAC, VLAN, Flow Director, management tables, reset state, service timing, interrupts, IMP/NCL firmware data, loopback, MAC tunnel interrupts, UMV usage, and PTP state.

## Important APIs/Data Structures

- Public functions: `hclge_dbg_cmd_send()`, `hclge_dbg_dump_rst_info()`, and `hclge_dbg_get_read_func()`.
- Command dispatch table: `hclge_dbg_cmd_func[]` maps `enum hnae3_dbg_cmd` to `read_func` callbacks.
- Register dump metadata: `hclge_dbg_reg_info[]` maps debug register commands to DFX message arrays, descriptor-count offsets, and opcodes.
- Large static label arrays such as `hclge_dbg_bios_common_reg`, `hclge_dbg_ssu_reg_*`, `hclge_dbg_igu_egu_reg`, `hclge_dbg_rpu_reg_*`, `hclge_dbg_ncsi_reg`, `hclge_dbg_rtc_reg`, `hclge_dbg_ppp_reg`, `hclge_dbg_rcb_reg`, and `hclge_dbg_tqp_reg` describe firmware DFX output.
- Dump helpers parse command payloads into seq_file output: MAC mode/frame/speed, DCB status, TM nodes/priority/qset/PG/map/port, QoS pause/priority/DSCP/buffer config, management table, FD TCAM/counters, VLAN filter/offload config, reset/service/interrupt state, IMP/NCL data, loopback, MAC lists, UMV, and PTP.

## Control Flow

`hclge_dbg_get_read_func()` is the dispatch entry. It obtains the PF device from the handle, scans `hclge_dbg_cmd_func[]`, and returns the matching read callback or `-EINVAL`.

Most callbacks derive `struct hclge_dev` from `seq_file` via `hclge_seq_file_to_hdev()`, issue firmware commands with either `hclge_cmd_send()` or the wrapper `hclge_dbg_cmd_send()`, decode descriptor data with endian conversion and bit extraction, then print stable text tables with `seq_printf()`.

`hclge_dbg_cmd_send()` prepares descriptor chains for read commands. It writes the requested index into `desc->data[0]`, adds `NEXT` flags for multi-BD commands, initializes each descriptor with the same opcode, and submits the chain. The DFX register paths first query BD counts with `hclge_dbg_get_dfx_bd_num()`, allocate descriptor arrays, then use label metadata to format only valid fields.

Feature-specific dumpers check capabilities before reading unsupported hardware. Examples include DCB checks for TC and buffer details, Flow Director support for TCAM/counter dumps, port VLAN bypass capability for VLAN state, and media type checks for some TM internals.

## Dependencies

The file includes Linux device, clock, and string-choice helpers plus `hclge_debugfs.h`, `hclge_err.h`, `hclge_main.h`, `hclge_regs.h`, `hclge_tm.h`, and `hnae3.h`. It relies on the command ABI from `hclge_cmd.h`, TM query helpers, HNAE3 debug command enums, MAC/VLAN/FD/ptp structures from the PF driver, kernel `seq_file`, spinlocks, mutexes, kfifo, local clock, and PCI VF counts.

## Integration Points

The primary integration point is the generic HNAE3 debugfs layer, which asks this file for a read callback by command ID. Error handling also uses `hclge_dbg_cmd_send()` and reset dump output. The file reads live PF driver state from `hclge_dev`, `hclge_vport`, `hnae3_knic_private_info`, FD rule lists, MAC lists, reset stats, service timestamps, interrupt allocation fields, VLAN state, and PTP state. It interacts with firmware through many opcodes defined in command headers.

## Risks

Debugfs reads can touch live hardware and mutable driver lists. The code uses locks around FD rule and MAC list iteration, but output may still represent a moment-in-time snapshot across multiple commands. Descriptor count and label metadata must stay aligned with firmware DFX layouts. Several dumps allocate descriptor arrays based on firmware-reported BD counts, so invalid counts must be rejected. Some output drains state, notably MAC tunnel interrupt logs via `kfifo_get()`. Capability checks are important; missing checks can turn debugfs reads into unsupported firmware commands.

## Test/Build Signals

Build signals include successful compilation against current `enum hnae3_dbg_cmd`, opcode, and payload definitions. Runtime signals include each debugfs command returning either formatted data or a clear `-EOPNOTSUPP`/`-EINVAL`, no firmware command errors for supported commands, no allocation failures under normal BD counts, lockdep-clean list iteration, and stable reset/VLAN/FD/PTP outputs. Exercising DCB-enabled and DCB-disabled hardware paths is important because many dumpers branch on capabilities.
