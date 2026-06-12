# Research: sources/linux/drivers/net/ethernet/broadcom/bnx2x/bnx2x_reg.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_558c79b95510_0001: lines 1-4703
- chunk_c7040b98336d_0002: lines 4704-7778

## Synthesized Findings

### chunk_558c79b95510_0001 lines 1-4703

# Chunk Research: chunk_558c79b95510_0001

Source: `sources/linux/drivers/net/ethernet/broadcom/bnx2x/bnx2x_reg.h`
Line range: 1-4703

## Scope

This chunk is the beginning of `bnx2x_reg.h`, a generated-style hardware register map for the Broadcom/QLogic bnx2x Everest NIC driver. It opens the include guard and defines MMIO register addresses, register-array base addresses, register-array sizes, and bit masks for many hardware blocks. There is almost no executable C logic in this range; the only non-macro API declaration is `extern const u32 dmae_reg_go_c[]` at line 871.

The file comments define access semantics used throughout the chunk: `R`, `RC`, `RW`, `ST`, `W`, `WB`, and `WR`. These comments are part of the API contract because callers must know whether reads clear status, writes are write-only or write-one-to-clear, and wide-bus regions require consecutive 32-bit accesses.

## API Surface

- Header guard: `BNX2X_REG_H` begins at lines 23-24 and remains open beyond this chunk.
- Hardware register address macros dominate the API. Major prefixes and visible ranges are:
  - `ATC` lines 26-43: address translation/cache interrupt, parity, and init registers.
  - `BRB1` lines 45-174: buffer block thresholds, pause/XON/XOFF settings, LLFC settings, statistics, guaranteed buffer accounting, and soft reset.
  - `CCM`, `CDU`, `CFC`, `CSDM`, `CSEM` lines 176-717: connection manager, context data unit, context fetch controller, Cstorm SDM, and Cstorm SEM registers.
  - `DBG`, `DMAE`, `DORQ`, `HC`, `IGU` lines 719-1012: debug parity, DMA engine command/go registers, doorbell queue, legacy host coalescing, and interrupt generation unit.
  - `MCP`, `MISC`, `MSTAT` lines 1013-1934: management processor, NVM/GPIO/AEU/reset/PLL/power/port-mode controls, and MAC statistics.
  - `NIG` lines 1904-2724: network interface gateway masks, MAC/BRB/PBF/LLH/PTP/LLFC/LED/port arbitration/status registers.
  - `PBF`, `PB`, `PGLUE_B`, `PRS` lines 2726-3393: packet buffer, PCI glue, function-level reset/error reporting, parser classification/headers/context-load registers.
  - `PXP2`, `PXP` lines 3394-3956: PCI request/host/glue, inbound interrupts, ILT/L2P, byte-swap, bandwidth, read/write queue controls, and host doorbell handling.
  - `QM`, `SEM_FAST`, `SRC`, `TCM`, `TM` lines 3959-4703: queue manager, SEM fast parity reset, searcher, Tstorm connection manager, and the beginning of timers.
- Register-array size macros visible here include `CCM_REG_XX_DESCR_TABLE_SIZE`, `CFC_REG_ACTIVITY_COUNTER_SIZE`, `CFC_REG_INFO_RAM_SIZE`, `CFC_REG_LINK_LIST_SIZE`, `DMAE_REG_CMD_MEM_SIZE`, `HC_REG_MAIN_MEMORY_SIZE`, `IGU_REG_MAPPING_MEMORY_SIZE`, and `TCM_REG_XX_DESCR_TABLE_SIZE`.
- Bit-mask macros use `(0x1 << n)` style for interrupt/status fields, for example ATC interrupt bits, HC config bits, IGU block config bits, NIG interrupt masks, PGLUE_B interrupt bits, and PXP2 interrupt bits.

## Control Flow And Hardware Flow

There is no function-level software control flow in this chunk. The effective flow is hardware sequencing encoded through register names and comments:

- Initialization flows use explicit init/start/done registers. Examples include ATC array init/done, PBF init bits, PXP2 read-side init start/done, CFC AC/CAM/LL init done, and credit-init registers for CM, DMAE, DORQ, CSDM, TCM, and TM.
- Interrupt handling flow generally follows status, mask, and clear/status-clear register triplets: `*_INT_STS`, `*_INT_MASK`, `*_INT_STS_CLR`, and `*_PRTY_STS`, `*_PRTY_MASK`, `*_PRTY_STS_CLR`. Many status-clear registers are `RC`, so ordinary reads can acknowledge hardware events.
- Doorbell flow is represented by DORQ and PXP host registers: doorbell extraction offsets, VF CID windows, doorbell FIFO thresholds/fill level/full state, response credits, and PXP host discard controls for close-gate handling.
- Packet RX/TX flow spans NIG, PRS, BRB1, PBF, QM, and CM registers. The chunk defines LLH classification keys, VLAN/MAC/IP/UDP/TCP matching, parser context-region selection, BRB backpressure thresholds, PBF task/credit accounting, NIG MAC/PBF/BRB interface enables, and QM physical queue/VOQ mappings.
- PCI/DMA flow spans DMAE, PGLUE_B, PXP2, and PXP registers. The chunk exposes DMAE command memory and go registers, PCI glue FLR/error/was-error registers, inbound interrupt tables, ILT/L2P ranges, endian/swap modes, request bandwidth settings, and PXP host zone permission memory.
- Queueing and arbitration flow appears in CSEM, CCM/TCM, NIG TX arbiter, PBF ETS arbiter, PXP2 request bandwidth arbiters, and QM WRR/VOQ/credit registers.

## State And Data

- Most macros name persistent device state in MMIO space, not software variables. State categories include interrupt state, parity state, clear-on-read latches, credits, thresholds, hardware FIFO occupancy, context memory bases, queues, port/VF/PF configuration, GPIO/SPIO pin state, PLL/reset state, and packet classification tables.
- Wide-bus (`WB`) regions expose hardware memories such as BRB LL RAM, CSEM fast/passive/pram memory, HC main memory, IGU mapping/prod-cons memory, NIG BMAC/PTP/timesync regions, CFC info/link-list memory, PXP/PXP2 tables, and TM linear timer physical addresses.
- Statistics registers are frequently clear-on-read or cyclic. Examples include BRB full/pause cycles, CSDM message counters, CSEM message counters, PRS packet counters, PBF credit/task counters, NIG RX/TX statistics, QM counters, and TM scan counters.
- Several state machines have close-gate or disable inputs: BRB soft reset, CSEM FIC/PAS disable, DMAE interface enables, DORQ IF/mode registers, PBF disable-new-task/disable-PF/VF, PXP/PXP2 input/discard controls, SRC soft reset, and many CM interface enables.
- Function and virtualization state is visible through PF/VF usage counters, VF CID ranges, PGLUE_B PF/VF FLR/error registers, IGU mapping memory, PXP zone permissions, and PXP2 pretend-function registers.

## Dependencies

- The macros depend on Linux integer typedefs, especially `u32` for the `dmae_reg_go_c` declaration. The type is not defined in this header and must be available through including translation units.
- Runtime users are expected to combine these constants with driver MMIO helpers such as register read/write, DMAE command programming, interrupt masking, parity handling, and chip-generation conditionals defined outside this chunk.
- Many values are meaningful only with chip-family knowledge (`E1`, `E1H`, `E1.5`, `E2`, `E3 B0`, four-port mode, MF mode, SR-IOV PF/VF mode). The constants themselves do not encode applicability checks.
- Comments reference named hardware register fields in generated notation, such as `~ccm_registers_*`, `~misc_registers_*`, and `~nig_registers_*`; those field-level definitions are not present in this chunk.
- Register arrays require callers to know indexing rules and stride. Some comments specify index semantics, but many array bases rely on external code conventions.

## Risks And Sharp Edges

- Clear-on-read semantics are common. Using `RC`/`ST` registers for diagnostics can acknowledge interrupts or zero statistics unexpectedly.
- Wide-bus regions require ordered consecutive 32-bit accesses. Treating `WB` addresses as ordinary scalar registers can produce partial or inconsistent hardware state.
- Several registers are write-only or write-one-to-clear. Read-modify-write patterns are unsafe for these definitions unless the access type is verified.
- There are duplicate macro definitions in this chunk: `DORQ_REG_RSPB_CRD_CNT` at lines 850 and 855, `MCP_REG_MCPR_CPU_PROGRAM_COUNTER` at lines 1015 and 1022, and the `NIG_LLH0_BRB1_DRV_MASK_REG_LLH0_BRB1_DRV_MASK_*` masks repeated at lines 1904-1908 and 1935-1939. They currently repeat identical values, but regenerated or edited copies could silently diverge.
- Some comments describe non-obvious hardware ordering constraints. The BRB1 free-list/parser-credit register at lines 55-61 warns that after reset the first RBC access must be a write and later RBC writes can hang the device.
- The header exposes reset, PLL, NVM, GPIO/SPIO, MCP scratch/NVM, and PCI pretend-function controls. Misuse can affect the whole device, not just one queue or port.
- Register applicability varies by chip generation; comments note removed registers and E3 B0 replacements in PBF/NIG. Callers must gate by hardware revision outside this header.
- Several bitfield comments contain typos or ambiguous ranges inherited from generated documentation. Consumers should not infer bit widths solely from prose when a named mask or implementation usage exists elsewhere.

## Unresolved Cross-Chunk References

- The include guard is not closed in this chunk; later chunks contain the remaining register definitions and final `#endif`.
- The `TM_REG_*` timer block starts at line 4665 and is cut off at `TM_REG_LIN0_PHY_ADDR` on line 4703. Later chunks must cover the rest of timer configuration, interrupt/parity registers, and any timer memory sizes.
- The `dmae_reg_go_c[]` declaration needs its definition, likely in a companion C file, to map DMAE command indexes to `DMAE_REG_GO_C*` addresses.
- This chunk defines only some numbered array entries for several blocks. Later chunks or external code may complete families such as PGLUE_B PF/VF tables, QM queue mappings, TM timer arrays, NIG port variants, and chip-generation-specific register sets.
- No access helpers are defined here. The actual semantics depend on external call sites that use these macros with MMIO read/write helpers, masking conventions, sleep/poll loops, and hardware reset sequencing.


### chunk_c7040b98336d_0002 lines 4704-7778

# Chunk Research: chunk_c7040b98336d_0002

Source path: `sources/linux/drivers/net/ethernet/broadcom/bnx2x/bnx2x_reg.h`  
Line range: 4704-7778

## Scope

This chunk is the final portion of `bnx2x_reg.h`. It starts in the middle of the timers/TM register definitions and runs through the end of the include guard. Most content is preprocessor constants for Broadcom NetXtreme II hardware register addresses, register fields, MDIO PHY registers, PCI/IGU address windows, and idle-check register probes. The only C function body in this range is the static inline `calc_crc8()` helper at lines 7726-7777.

## APIs And Definitions

- Timer/TSDM/TSEM/UCM register constants at lines 4704-5189 expose GRC offsets for timer context setup, SDM queue counters, parity and interrupt state, SEM arbitration, SEM memories, CM interface enables, WRR weights, initial credits, message length mismatch latches, context region sizes, and XX protection tables.
- UMAC, USDM, USEM, XCM, XMAC, XSDM, and XSEM constants at lines 5190-5996 define MAC command bits, EEE controls, MAC address and MTU offsets, SDM event/counter/parity registers, SEM thread/arbitration registers, XCM message path controls, and XMAC pause/PFC/fault/EEE offsets.
- MCP/NVM, BMAC, EMAC, MISC, hardware-lock, and attention constants at lines 5997-6326 are public masks used by reset, flash/NVRAM, MDIO, GPIO/SPIO, interrupt, parity, and recovery code paths. The `GENERAL_ATTEN_WORD()` and `GENERAL_ATTEN_OFFSET()` macros translate general attention numbers into attention-register word/bit positions.
- GRC base addresses and PCI configuration constants at lines 6327-6556 provide base address constants for almost every hardware block, PCI config-space offsets, BAR sizing fields, MSI/MSI-X controls, power-management fields, ME register location, and VF MSIX/PF initial-VF fields.
- PXPCS and PCIe error status constants at lines 6556-6778 define write-clear and read-only PCIe error attention/status bits for functions 0-1, 2-4, and 5-7.
- BAR, ME, VF address-window, MDIO, Warpcore, GPHY, and IGU constants at lines 6781-7623 define internal BAR windows, PF/VF identity bitfields, VF visible register ranges, CL73/CL37 autonegotiation registers, lane RX/TX tuning, speed/status masks, Broadcom PHY-specific mailbox registers, Warpcore clause 45 registers, IGU command/memory ranges, PF/VF configuration bits, FID encoding, and mapping-memory entry fields.
- CDU reserved-value helpers at lines 7626-7642 expose `CDU_VALID_DATA()`, `CDU_CRC8()`, `CDU_RSRVD_VALUE_TYPE_A()`, `CDU_RSRVD_VALUE_TYPE_B()`, and `CDU_RSRVD_INVALIDATE_CONTEXT_VALUE()`. These are expression macros for CDU context validation bytes.
- IdleChk register constants at lines 7644-7718 identify PXP/PXP2/PBF/QM/NIG registers used by idle-check logic to confirm empty FIFOs, credit state, task counters, VOQ mappings, and invalid-access/error state.
- `calc_crc8(u32 data, u8 crc)` at lines 7726-7777 is a header-inline helper that computes an 8-bit CRC over a 32-bit word using a hard-coded XOR network translated from Verilog.

## Control Flow

The register constants themselves do not execute. They are consumed by driver code through register access macros and helper APIs elsewhere in the driver, such as `REG_RD`, `REG_WR`, `EMAC_WR`, MDIO access helpers, IGU setup, reset sequencing, NVRAM commands, stats DMA setup, and parity/attention handlers.

The visible executable control flow is only `calc_crc8()`:

1. It copies the 32 input data bits into local array `D[32]`, least-significant bit first, shifting `data` right each iteration.
2. It copies the 8 input CRC bits into local array `C[8]`, also least-significant bit first.
3. It computes `NewCRC[0]` through `NewCRC[7]` from fixed XOR combinations of `D[]` and `C[]`.
4. It folds those bits back into `crc_res` with `crc_res |= NewCRC[i] << i` and returns the byte.

The CDU macros form a compile-time expression flow around that helper: `CDU_VALID_DATA()` packs CID, region, and type; `CDU_CRC8()` passes that packed word into `calc_crc8()` with seed `0xff`; `CDU_RSRVD_VALUE_TYPE_A()` sets the high valid bit and embeds the low seven CRC bits.

## State And Hardware Effects

This chunk defines access points to mutable hardware state but does not mutate state directly. The constants describe several state classes:

- Read/write control state: interface enable bits for CM/SDM/SEM/STORM/QM/TM/PXP paths, SEM arbitration tables, MAC TX/RX enable/reset bits, pause/PFC configuration, BAR sizing, PCI power and MSI/MSI-X configuration, PHY autonegotiation, EEE, and lane tuning.
- Read-only or status state: SDM command counters, SEM message counters, sleeping-thread validity, FIFO-empty probes, PCIe error status, MDIO link/speed/autonegotiation status, and idle-check queue/FIFO state.
- Read-clear or write-clear state: parity status clear registers, message-length mismatch latches, PCIe error attention/status bits, and XMAC local/remote fault clear bits.
- Reset and lock state: MISC reset register masks, MCP NVM arbitration fields, NVRAM command fields, and hardware-lock resource numbers used by shared management flows.
- Interrupt and attention state: AEU attention masks, storm/MCP fatal attention bits, IGU PF/VF configuration bits, IGU mapping-memory entry fields, and IGU command address windows.

Because the header only assigns symbolic names, the actual ordering requirements are enforced by users in other source files. The comments still encode important ordering and safety expectations, for example interrupt tables should not be accessed "in the middle of the work", several credits "must be initialized" at startup, and multiple SEM arbitration elements must be distinct.

## Dependencies

- C type dependencies: `calc_crc8()` requires Linux-style integer typedefs `u8` and `u32`, supplied before or through users of this header.
- Cross-file use found in this repository: `CDU_RSRVD_VALUE_TYPE_A()` is used in `bnx2x_cmn.c` when computing CDU reserved bytes for connection context handling. IGU PF and mapping-memory masks are used by `bnx2x_main.c` and `bnx2x_sriov.c`. AEU attention bits are consumed by main interrupt/parity handling and aggregate parity masks in `bnx2x.h`/`bnx2x_init.h`. EMAC/BIGMAC/XMAC/MISC/HW_LOCK/MCPR_NVM/PXP_VF constants are used by reset, stats, ethtool NVRAM, MDIO/GPIO/SPIO, SR-IOV, and VF/PF paths.
- Cross-chunk definitions: many base register constants referenced by users, such as `IGU_REG_MAPPING_MEMORY`, `IGU_REG_MAPPING_MEMORY_SIZE`, and `MCP_REG_MCPR_NVM_*`, are outside this line range in earlier parts of `bnx2x_reg.h`.
- External or unresolved constants: `IGU_CMD_INT_ACK_UPPER` and `IGU_CMD_E2_PROD_UPD_UPPER` depend on `MAX_SB_PER_PORT` and `NUM_OF_PORTS_PER_PATH`; `PXP_VF_ADDR_USDM_QUEUES_SIZE` and `PXP_VF_ADDR_CSDM_GLOBAL_SIZE` depend on `PXP_VF_ADRR_NUM_QUEUES`, `PXP_ADDR_QUEUE_SIZE`, and `PXP_ADDR_REG_SIZE`. These names are not defined in this visible chunk and were not found elsewhere under the same `bnx2x` directory by a local text search.

## Risks And Edge Cases

- `CDU_RSRVD_VALUE_TYPE_B(_crc, _type)` appears internally inconsistent: it accepts `_crc` and `_type`, but its body references `_cid` and `_region`, ignores `_crc`, and uses `((_type)&0xf << 3)`, where C precedence makes the shift bind before bitwise AND. This macro was not found as used in the local `bnx2x` driver tree, but it is a compile-time break or wrong-value risk if used.
- `calc_crc8()` is defined after macros that call it. This is fine for macro expansion as long as a macro is expanded only after the function definition is visible in the translation unit, which holds for normal full-header inclusion. Moving the helper or extracting macro fragments could break that assumption.
- The `calc_crc8()` comment says "split the data into 31 bits", but the loop processes 32 bits. The code and array sizing indicate 32 bits; the comment is likely stale.
- Many register bit masks use signed `1 << 31` or long-suffixed `1L << n` forms. On the kernel targets this is typical, but consumers must preserve the expected integer width when combining or casting masks.
- Several constants encode write-clear/read-clear semantics. Accidentally reading from clear-on-read addresses or writing full masks to write-clear PCIe/parity fields can acknowledge errors prematurely.
- Register families are highly repetitive across T/C/U/X storm, SDM, and SEM blocks. Copy/paste naming mistakes are plausible; this chunk visibly repeats `MDIO_TX0_TX_DRIVER_*` field names under TX1, TX2, and TX3 banks rather than defining lane-specific aliases.
- The range ends the header with `#endif /* BNX2X_REG_H */`; any merge or chunk synthesis must preserve include-guard balance with earlier chunks.

## Unresolved Cross-Chunk References

- The beginning of the TM register block is before line 4704, so earlier timer registers and any block-level comments are outside this chunk.
- The include guard opening, includes, and typedef availability are outside this chunk.
- Definitions for `MAX_SB_PER_PORT`, `NUM_OF_PORTS_PER_PATH`, `PXP_VF_ADRR_NUM_QUEUES`, `PXP_ADDR_QUEUE_SIZE`, and `PXP_ADDR_REG_SIZE` are not visible in this chunk and were not found in the local `bnx2x` subtree. They may be generated, removed, supplied by a broader kernel header in another tree version, or stale unused macros.
- The hardware access helpers and sequencing logic that give these constants behavior are in other files, notably `bnx2x_main.c`, `bnx2x_cmn.c`, `bnx2x_sriov.c`, `bnx2x_ethtool.c`, `bnx2x_stats.c`, `bnx2x_init.h`, and `bnx2x.h`.

