# Research: sources/linux/drivers/accel/habanalabs/gaudi/gaudi_security.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_6ad0a311e1a7_0001: lines 1-5152
- chunk_4816dbd6bf0b_0002: lines 5153-10058
- chunk_a102aa1244ac_0003: lines 10059-13079

## Synthesized Findings

### chunk_6ad0a311e1a7_0001 lines 1-5152

# Chunk Research: chunk_6ad0a311e1a7_0001

Source: `sources/linux/drivers/accel/habanalabs/gaudi/gaudi_security.c`, lines 1-5152.

## Scope Summary

This chunk begins the Gaudi security/protection-bit implementation. It contains:

- Static range-register address tables for LBW and HBW security range programming.
- The local helper `gaudi_pb_set_block()`.
- The complete `gaudi_init_mme_protection_bits()` function.
- The beginning and most of `gaudi_init_dma_protection_bits()`, ending mid-function while programming DMA7 core protection masks.

The code is low-level MMIO programming. It primarily computes protection-bit shadow register addresses from Gaudi MMIO register constants and writes masks with `WREG32()`.

## APIs and Entry Points

- `gaudi_pb_set_block(struct hl_device *hdev, u64 base)` is a private helper at lines 477-485. It computes `pb_addr = base - CFG_BASE + PROT_BITS_OFFS`, then writes zero to every 32-bit protection-bit word until the offset reaches the next 4 KB boundary. The comment says this marks a block as protected.
- `gaudi_init_mme_protection_bits(struct hl_device *hdev)` is a private initializer at lines 487-1469. It protects MME block regions and selectively programs protection-bit words for MME control/QM registers.
- `gaudi_init_dma_protection_bits(struct hl_device *hdev)` starts at line 1471 and continues beyond this chunk. Within lines 1471-5152 it protects DMA interface blocks conditionally and programs DMA0-DMA7 QM protection-bit masks plus DMA0-DMA7 core masks through the middle of DMA7 core programming.
- The top-level public APIs are not defined in this chunk, but visible later references show these private initializers are called by `gaudi_init_protection_bits()` and ultimately by `gaudi_init_security()` outside this line range.

## Static Register Tables

Lines 11-13 define table sizes:

- `GAUDI_NUMBER_OF_LBW_RR_REGS` = 28.
- `GAUDI_NUMBER_OF_HBW_RR_REGS` = 24.
- `GAUDI_NUMBER_OF_LBW_RANGES` = 10.

Lines 15-199 define LBW range-register arrays:

- `gaudi_rr_lbw_hit_aw_regs`
- `gaudi_rr_lbw_hit_ar_regs`
- `gaudi_rr_lbw_min_aw_regs`
- `gaudi_rr_lbw_max_aw_regs`
- `gaudi_rr_lbw_min_ar_regs`
- `gaudi_rr_lbw_max_ar_regs`

Each LBW table has 28 register addresses. The address order covers DMA interface LBW protection registers first, then SIF router registers 0-7, then NIF router registers 0-7. The arrays split write/read direction (`AW`/`AR`) and hit/min/max registers.

Lines 201-469 define HBW range-register arrays:

- `gaudi_rr_hbw_hit_aw_regs`
- `gaudi_rr_hbw_hit_ar_regs`
- `gaudi_rr_hbw_base_low_aw_regs`
- `gaudi_rr_hbw_base_high_aw_regs`
- `gaudi_rr_hbw_mask_low_aw_regs`
- `gaudi_rr_hbw_mask_high_aw_regs`
- `gaudi_rr_hbw_base_low_ar_regs`
- `gaudi_rr_hbw_base_high_ar_regs`
- `gaudi_rr_hbw_mask_low_ar_regs`
- `gaudi_rr_hbw_mask_high_ar_regs`

Each HBW table has 24 register addresses. The order covers DMA interface down-channel security ranges, then SIF router control registers 0-7, then NIF router control registers 0-7. These tables are data dependencies for later range-register initialization outside this chunk.

## Control Flow

`gaudi_pb_set_block()` has one simple loop:

1. Convert a block base address into its protection-bit MMIO address by subtracting `CFG_BASE` and adding `PROT_BITS_OFFS`.
2. While the computed address still has a nonzero 4 KB page offset, write zero to the current protection-bit word and advance by four bytes.

`gaudi_init_mme_protection_bits()` proceeds in a fixed sequence:

1. Protects MME accelerator, SBAB, and PRTN blocks for MME0-MME3 using `gaudi_pb_set_block()`.
2. Writes zero to the last protection-bit word (`+ 0x7C`) of MME0-MME3 CTRL blocks and MME0/MME2 QM blocks.
3. Programs selected MME0 CTRL and QM protection-bit words with inverted masks (`~mask`).
4. Programs selected MME1 CTRL protection-bit words, then comments that MME1 is a slave and its whole QM block is protected with range registers.
5. Programs selected MME2 CTRL and QM protection-bit words with the same general shape as MME0.
6. Programs selected MME3 CTRL protection-bit words, then comments that MME3 is a slave and its whole QM block is protected with range registers.

The MME QM mask groups are organized by register page/word anchors, including global config/status, PQ, CQ, CP message bases, CP LDMA offsets, CP status/debug/user fields, arbiter credit/status fields, local range/rate-limit fields, APB gateway fields, and memory-init busy state. MME0 and MME2 receive the full QM treatment; MME1 and MME3 only get CTRL masks in this function.

`gaudi_init_dma_protection_bits()` begins with firmware-security-sensitive block protection:

1. If `!hdev->asic_prop.fw_security_enabled`, it protects selected DMA interface blocks for east-south, west-north, and east-north DMA interfaces, including down-channel blocks and `mmDMA_E_PLL_BASE`.
2. It always writes zero to the last protection-bit word (`+ 0x7C`) for DMA0-DMA7 QM blocks and DMA0-DMA7 core blocks.
3. It programs DMA0-DMA7 QM masks. Each DMA QM instance follows the same repeated register-family pattern: global config/status, PQ, CQ, CP message base, CP LDMA offset, CP status/current instruction/barrier/debug/user fields, arbiter config/credit/status fields, local range/rate-limit/APB gateway/error fields, and global memory-init busy.
4. It then programs DMA0-DMA6 core masks completely inside this chunk, and starts DMA7 core masks. The DMA core groups include CFG, PROT/security properties, read/write outstanding/cache/user/rate-limit/error fields, status fields, and read-debug/debug-counter fields.
5. The line range ends at line 5152 in the middle of the DMA7 core read/write/rate-limit/error mask group.

There are no dynamic loops in the MME or DMA initializer bodies. The code is a long, generated-style sequence of direct MMIO writes.

## State and Data Mutated

- Hardware protection-bit registers are mutated through `WREG32()`.
- `hdev` is passed through to `WREG32()` via macro expansion and is read directly for `hdev->asic_prop.fw_security_enabled`.
- Local state is limited to `u32 pb_addr`, `u32 mask`, and `u8 word_offset`.
- `pb_addr` is computed from a register address aligned to a 4 KB page plus `PROT_BITS_OFFS`.
- `word_offset` selects the relevant protection-bit word inside the protection-bit page using `((reg & PROT_BITS_OFFS) >> 7) << 2`.
- `mask` is built as a set of bits derived from register offsets: `1U << ((reg & 0x7F) >> 2)`.
- Most writes use `WREG32(pb_addr + word_offset, ~mask)`, so the listed registers in a group are treated differently from the rest of the word. Given the helper comment and surrounding sequence, this appears to protect whole blocks first and then selectively allow or configure access for specific registers.

## Dependencies

- Includes:
  - `gaudiP.h`
  - `../include/gaudi/asic_reg/gaudi_regs.h`
- Gaudi address constants come from generated/register headers, especially `mmMME*`, `mmDMA*`, `mmSIF*`, and `mmNIF*` symbols.
- `CFG_BASE` and `PROT_BITS_OFFS` are Gaudi constants from `include/gaudi/gaudi.h`.
- `WREG32` is a common HabanaLabs MMIO-write macro that dispatches through `hdev->asic_funcs->wreg`.
- `struct hl_device`, `hdev->asic_prop`, and `fw_security_enabled` are common driver data structures/fields from HabanaLabs common headers.
- Later code outside this chunk consumes the range-register arrays and calls the private initializer functions.

## Risks and Invariants

- The code relies on all grouped registers sharing the same protection-bit word derived from the chosen `pb_addr` and `word_offset` anchor. If a register constant moves to a different protection-bit word, the mask may silently program the wrong access bitmap.
- `mask` uses `1U << ((reg & 0x7F) >> 2)`. This assumes 32-bit register spacing and a maximum bit index of 31. Any malformed or unexpected register offset could make this invalid.
- `word_offset` is `u8`; current values appear small because `PROT_BITS_OFFS` is `0xF80`, but this is coupled to the hardware protection-bit layout.
- The repeated generated-style blocks make omissions and copy/paste mismatches hard to audit manually. Examples visible in this chunk include repeated MME0/MME2 and DMA0-DMA7 patterns where one missing register would not be structurally obvious.
- The chunk boundary cuts through `gaudi_init_dma_protection_bits()`, so the function cannot be understood as complete from this chunk alone.
- The condition around `fw_security_enabled` changes which DMA interface blocks are explicitly protected by this function. Correctness depends on firmware taking responsibility for those blocks when firmware security is enabled.

## Unresolved Cross-Chunk References

- `gaudi_init_dma_protection_bits()` continues past line 5152. The completion of DMA7 core mask programming, any remaining DMA blocks, and the function close are outside this chunk.
- The static range-register arrays are only defined here; their actual programming is performed later by `gaudi_init_range_registers_lbw()` and `gaudi_init_range_registers_hbw()` outside this chunk.
- `gaudi_init_mme_protection_bits()` and `gaudi_init_dma_protection_bits()` are private helpers; their call ordering relative to NIC, TPC, and range-register initialization is outside this chunk.
- `gaudi_init_security()` and `gaudi_ack_protection_bits_errors()` are declared in `gaudiP.h` but implemented outside this chunk.
- The meaning of zero versus one in protection-bit words is inferred from local naming and write patterns. The definitive semantic contract is in the hardware security model and common security helpers outside this chunk.


### chunk_4816dbd6bf0b_0002 lines 5153-10058

# Chunk Research: chunk_4816dbd6bf0b_0002

Source path: `sources/linux/drivers/accel/habanalabs/gaudi/gaudi_security.c`  
Line range: 5153-10058

## Scope

This chunk covers the end of the DMA protection-bit initializer, all of
`gaudi_init_nic_protection_bits()`, and the beginning of
`gaudi_init_tpc_protection_bits()`. The code is almost entirely straight-line
MMIO programming that calculates protection-bit word addresses and writes
inverted bit masks with `WREG32()`.

## APIs and Entry Points

- Lines 5153-5184 are a continuation from the previous chunk inside
  `gaudi_init_dma_protection_bits()`. The visible tail protects DMA7 core
  status and debug-memory/debug-counter registers.
- `static void gaudi_init_nic_protection_bits(struct hl_device *hdev)` starts
  at line 5187 and completes at line 9155. It initializes protection bits for
  NIC0 through NIC4, queue managers QM0 and QM1 for each NIC.
- `static void gaudi_init_tpc_protection_bits(struct hl_device *hdev)` starts
  at line 9158 and continues beyond this chunk. Lines 9158-10058 cover the
  firmware-security gate, all TPC0 QM/CFG protection programming, all TPC1 QM
  programming, and the start of TPC1 CFG programming.

The functions are private helpers. The visible caller relationship is resolved
outside this chunk: `gaudi_init_protection_bits()` later calls
`gaudi_init_nic_protection_bits(hdev)` and
`gaudi_init_tpc_protection_bits(hdev)` after DMA and MME protection setup.

## Control Flow

- The DMA tail and the complete NIC initializer are straight-line register
  programming with no loops, returns, or error branches in this chunk.
- Each protection word follows the same pattern:
  - derive `pb_addr` from a representative register page using
    `(register & ~0xFFF) + PROT_BITS_OFFS`;
  - derive `word_offset` from bits 7-11 with
    `((register & PROT_BITS_OFFS) >> 7) << 2`;
  - build a `u32 mask` from one or more register offsets using
    `1U << ((register & 0x7F) >> 2)`;
  - write `~mask` to `pb_addr + word_offset`, clearing the selected protection
    bits and leaving unlisted bits set.
- `gaudi_init_nic_protection_bits()` begins each NIC instance by writing `0` to
  the final protection-bit word for both queue-manager blocks:
  `mmNICn_QM0_BASE - CFG_BASE + PROT_BITS_OFFS + 0x7C` and the matching QM1
  address. This secures the protection-bit registers themselves for that block.
- `gaudi_init_tpc_protection_bits()` has the only branch in the requested
  range. If `!hdev->asic_prop.fw_security_enabled`, it calls
  `gaudi_pb_set_block()` for `mmTPC0_E2E_CRED_BASE` through
  `mmTPC7_E2E_CRED_BASE`, securing full TPC E2E credential blocks before the
  per-register QM/CFG mask writes. It then proceeds unconditionally into TPC
  QM/CFG programming.

## State and Data Written

- The chunk mutates hardware protection-bit MMIO state only. It does not update
  software-owned persistent fields, allocate memory, return status, or acquire
  locks.
- Local state is limited to `u32 pb_addr`, `u32 mask`, and `u8 word_offset`.
  These locals are repeatedly overwritten for each protection-bit word.
- The meaning of the written value is inverted: a bit cleared in hardware means
  the represented register can only be accessed by a secured entity, while a bit
  left set permits non-secure access. The code therefore writes `~mask` after
  collecting the registers that should become protected.
- `gaudi_pb_set_block()` is used in the TPC branch to clear every protection-bit
  word in whole E2E credential register blocks. Its implementation is outside
  this chunk but visible earlier in the same source file.

## NIC Protection Coverage

`gaudi_init_nic_protection_bits()` programs ten queue-manager blocks:
`NIC0_QM0`, `NIC0_QM1`, `NIC1_QM0`, `NIC1_QM1`, `NIC2_QM0`, `NIC2_QM1`,
`NIC3_QM0`, `NIC3_QM1`, `NIC4_QM0`, and `NIC4_QM1`.

For each NIC/QM block, the same register families are protected:

- global configuration, global protection, secure/non-secure property, status,
  and message-enable registers;
- producer queue registers including base, size, PI/CI, config, ARUSER, and
  status fields;
- completion queue registers including status, pointers, sizes, controls, and
  FIFO counters;
- command processor message-base, LDMA offset, status/current-instruction,
  barrier, debug, ARUSER, and AWUSER registers;
- arbiter config, master-credit availability, choice/selection, inflight,
  message AXI user, state/status, error, credit-status, and CGM registers;
- local range, strict-priority/rate-limit/cache, indirect gateway, and global
  error address/data registers;
- `GLBL_MEM_INIT_BUSY` for the queue-manager block.

The implementation is manually unrolled rather than table-driven. The repeated
shape makes the intended coverage easy to compare across NIC instances, but any
register addition or typo must be replicated in every NIC/QM block by hand.

## TPC Protection Coverage in This Chunk

The TPC initializer begins by optionally protecting TPC0-TPC7 E2E credential
blocks when firmware security is disabled. It then writes the final protection
word for `TPC0_QM` and `TPC0_CFG`, programs TPC0 QM masks, and programs TPC0
CFG masks.

TPC0 QM coverage mirrors the NIC QM pattern: global config/properties/status,
PQ/CQ, CP message/LDMA/debug/user fields, arbiter credit and status groups,
local-range/rate-limit/cache/indirect-gateway fields, and
`GLBL_MEM_INIT_BUSY`.

TPC0 CFG coverage includes:

- `ROUND_CSR`;
- `PROT`, vector/scalar flags, config base/subtract, stall, icache base,
  read/write rate limits, MSS config, interrupt cause/mask, work-queue credits,
  ARUSER/AWUSER, and opcode execution;
- TSB max size, debug-memory access, TSB/WQ inflight counters, total counters,
  IRQ occupy counter, and functional MBIST control/pattern/memory registers.

After TPC0, the chunk writes the final protection word for `TPC1_QM` and
`TPC1_CFG`, completes TPC1 QM coverage with the same families as TPC0, and
starts TPC1 CFG coverage. The chunk ends after computing `word_offset` for
`mmTPC1_CFG_TSB_CFG_MAX_SIZE`; the mask construction and `WREG32()` for that
protection word continue in the next chunk.

## Dependencies

- `struct hl_device` and `hdev->asic_prop.fw_security_enabled` control whether
  TPC E2E credential blocks are protected wholesale.
- `WREG32()` is the MMIO write primitive used throughout the chunk.
- `gaudi_pb_set_block()` is called from the TPC branch and depends on `CFG_BASE`
  and `PROT_BITS_OFFS` to find a block's protection-bit range.
- Register-address macros such as `mmNIC0_QM0_GLBL_CFG0`,
  `mmNIC4_QM1_GLBL_MEM_INIT_BUSY`, `mmTPC0_QM_GLBL_CFG0`,
  and `mmTPC1_CFG_TSB_CFG_MAX_SIZE` come from Gaudi register definition headers.
- The address math relies on the Gaudi protection-bit layout documented later
  near `gaudi_init_protection_bits()`: the last 128 bytes of each 4 KiB register
  block contain one protection bit per register.

## Risks and Edge Cases

- There is no readback, timeout, or error handling for `WREG32()` writes. Any
  bus fault or register-map mismatch would not be detected locally.
- Manual unrolling creates high maintenance risk. NIC0-NIC4 and QM0/QM1 blocks
  must remain symmetric where hardware expects symmetry; a missed register in
  one block would silently leave that register accessible according to the
  default protection-bit state.
- The mask calculation assumes all registers grouped into one write share the
  same 4 KiB page and protection-bit word selected by the seed register. If a
  future register macro crosses a word boundary, its bit would be written to the
  wrong protection word.
- The code uses `~mask` with `mask` as `u32`, which is correct for `WREG32()` but
  relies on the write primitive treating the value as a 32-bit register value.
- `word_offset` is `u8`; the computed offsets are within the 128-byte
  protection-bit area, so this is expected, but the type would hide invalid
  larger offsets if the address math changed.
- The TPC E2E credential block behavior differs depending on firmware security.
  The reason those full blocks are only protected when firmware security is
  disabled is not explained in this chunk.

## Unresolved Cross-Chunk References

- The chunk begins inside `gaudi_init_dma_protection_bits()`. Earlier DMA7 setup,
  the start of the function, and DMA0-DMA6 coverage are in the previous chunk.
- `gaudi_pb_set_block()` is used here but defined earlier. Its behavior is
  summarized from the same source file, but the full helper body is outside the
  requested line range.
- `gaudi_init_tpc_protection_bits()` continues after line 10058. Remaining TPC1
  CFG mask writes and TPC2-TPC7 programming must be read in the next chunk.
- The top-level sequencing and comments that describe the protection-bit layout
  are later in `gaudi_init_protection_bits()`, outside this line range.
- Register macro definitions and `WREG32()` semantics are external to this file
  and must be resolved through the Habanalabs/Gaudi register and device headers.


### chunk_a102aa1244ac_0003 lines 10059-13079

# Chunk Research: chunk_a102aa1244ac_0003

Source path: `sources/linux/drivers/accel/habanalabs/gaudi/gaudi_security.c`
Line range: 10059-13079

## Scope

This chunk starts in the middle of `gaudi_init_tpc_protection_bits()` and runs through the end of `gaudi_security.c`. It covers the tail of protection-bit programming for TPC1, full protection-bit programming for TPC2 through TPC7, the wrapper `gaudi_init_protection_bits()`, LBW and HBW range-register initialization, the public `gaudi_init_security()` entry point, and an empty `gaudi_ack_protection_bits_errors()` stub.

The protection-bit code is hand-expanded MMIO programming. It repeatedly computes a protection-bit register address and mask from Gaudi register macros, then writes `~mask` with `WREG32()` so selected register bits are cleared and therefore secure-only.

## APIs And Functions

- `gaudi_init_tpc_protection_bits(struct hl_device *hdev)` is already open before this chunk. The visible portion programs protected TPC queue-manager and TPC config registers for TPC2-TPC7 and the final TPC1 config/debug/MBIST group.
- `gaudi_init_protection_bits(struct hl_device *hdev)` initializes the whole register protection-bit model. It optionally secures PLL blocks when firmware security is disabled, then calls DMA, MME, NIC, and TPC protection initializers.
- `gaudi_init_range_registers_lbw(struct hl_device *hdev)` initializes low-bandwidth range registers for 10 address ranges across all LBW range-register instances.
- `gaudi_init_range_registers_hbw(struct hl_device *hdev)` initializes high-bandwidth range registers for DRAM, SRAM, PSOC scratchpad, PCIe firmware SRAM, SPI flash, and optionally host space.
- `gaudi_init_security(struct hl_device *hdev)` is the public security setup entry point. It applies a firmware-security-disabled MME erratum override, initializes LBW and HBW range registers, then initializes protection bits.
- `gaudi_ack_protection_bits_errors(struct hl_device *hdev)` is defined but empty.

## Control Flow

`gaudi_init_security()` is the top-level sequence visible in this chunk. If `hdev->asic_prop.fw_security_enabled` is false, it writes `0x2` to MME0-MME3 `SBAB_PROT` and `ACC_PROT` registers for erratum GAUDI0500 and enables a RAZWI return-value behavior via `WREG32(0xC01B28, 0x1)`. It then calls `gaudi_init_range_registers_lbw()`, `gaudi_init_range_registers_hbw()`, and `gaudi_init_protection_bits()` in that order.

`gaudi_init_protection_bits()` conditionally secures five PLL blocks through `gaudi_pb_set_block()` only when firmware security is disabled. It always invokes the DMA, MME, NIC, and TPC protection-bit initializers.

`gaudi_init_tpc_protection_bits()` has no loops in the visible range. The visible control flow is a long straight-line sequence of `pb_addr`, `word_offset`, and `mask` calculations followed by `WREG32(pb_addr + word_offset, ~mask)`. Each TPC instance repeats the same groups: QM global registers, producer queue registers, completion queue status/control registers, command-processor message/LDMA/current-instruction/barrier/debug/AXI-user registers, arbiter credit/status/rate-limit/local-range/indirect-gateway/error registers, and TPC CFG registers including protection, flags, base/subtract, stall, rate-limit, interrupt, ARUSER/AWUSER, opcode, debug memory, counters, and MBIST registers. For each TPC2-TPC7 block the code also writes the last protection-bit word for the TPC QM and CFG blocks to `0`, securing the protection bits themselves.

`gaudi_init_range_registers_lbw()` first fills two local arrays with 10 LBW start and end boundaries. It then loops over `GAUDI_NUMBER_OF_LBW_RR_REGS` and enables all 10 LBW ranges for both AW and AR hits by writing `(1 << GAUDI_NUMBER_OF_LBW_RANGES) - 1`. A nested loop writes per-range minimum and maximum values for AW and AR tables, using `(j << 2)` to address consecutive range slots.

`gaudi_init_range_registers_hbw()` loops over `GAUDI_NUMBER_OF_HBW_RR_REGS`. The first loop enables AW hit bits `0x1F` and AR hit bits `0x1D`, meaning the visible code enables five AW ranges but only DRAM, scratchpad, PCIe FW SRAM, and SPI flash on AR. The second loop writes low/high base and mask registers for each range. If `gaudi->hw_cap_initialized & HW_CAP_MMU` is set, the host-protection range at slot `+20` is skipped; otherwise slot `+20` is programmed with zero bases/masks and high mask `0xFFF80`.

## State And Data Effects

- All meaningful effects are MMIO writes via `WREG32()`. There are no returned status codes and no visible error handling.
- Protection-bit writes modify device access permissions. The comments in `gaudi_init_protection_bits()` state that cleared bits mean secure-only access, while set bits mean any entity can access the represented register.
- `pb_addr` and `word_offset` are transient locals used to locate the 32-bit word inside the protection-bit tail of a 4 KB register block. `mask` records the protected registers within that word.
- The TPC protection code writes inverted masks, so every bit not listed in `mask` becomes `1` for that protection-bit word. This preserves open access for non-listed registers in the same word while securing selected registers.
- LBW range-register state is initialized to block or classify accesses outside the 10 configured windows. The code uses start values one below the intended lower bound and end values one above the intended upper bound, matching the apparent exclusive-bound hardware convention.
- HBW range-register state protects DRAM first 512 MB, a write-only/read-restricted 128-byte SRAM area, PSOC scratchpad, PCIe firmware SRAM, SPI flash, and host space when the MMU is not initialized.
- `gaudi_ack_protection_bits_errors()` currently has no state effect despite its name.

## Dependencies

- The file-local range-register arrays and counts are defined before this chunk: `GAUDI_NUMBER_OF_LBW_RR_REGS` is 28, `GAUDI_NUMBER_OF_HBW_RR_REGS` is 24, `GAUDI_NUMBER_OF_LBW_RANGES` is 10, and arrays such as `gaudi_rr_lbw_hit_aw_regs[]`, `gaudi_rr_lbw_min_aw_regs[]`, `gaudi_rr_hbw_base_low_aw_regs[]`, and `gaudi_rr_hbw_mask_high_ar_regs[]` map logical range-register instances to MMIO addresses.
- Register-address and block-base macros such as `mmTPC2_QM_GLBL_CFG0`, `mmTPC7_CFG_FUNC_MBIST_MEM_9`, `mmMME0_SBAB_PROT`, and `mmTPC7_CFG_BASE` come from generated Gaudi ASIC register headers.
- Address constants are provided by Gaudi headers: `CFG_BASE`, `PROT_BITS_OFFS`, `DRAM_PHYS_BASE`, `SRAM_BASE_ADDR`, `PSOC_SCRATCHPAD_ADDR`, `PCIE_FW_SRAM_ADDR`, and `SPI_FLASH_BASE_ADDR`.
- `WREG32()`, `lower_32_bits()`, `upper_32_bits()`, `BIT()`, `struct hl_device`, `struct gaudi_device`, `hdev->asic_prop.fw_security_enabled`, and `hdev->asic_specific` are external driver/kernel dependencies.
- `HW_CAP_MMU` is defined in Gaudi private headers and controls whether the host HBW protection range is programmed.
- `gaudi_pb_set_block()`, `gaudi_init_dma_protection_bits()`, `gaudi_init_mme_protection_bits()`, and `gaudi_init_nic_protection_bits()` are defined before this chunk.

## Risks And Invariants

- The chunk starts mid-expression at line 10059. The first visible TPC1 block depends on `pb_addr = (mmTPC1_CFG_TSB_CFG_MAX_SIZE & ~0xFFF) + PROT_BITS_OFFS` from the previous line, so this range is not syntactically independent.
- The hand-expanded TPC2-TPC7 sequences must stay instance-aligned. A copied `mmTPCn_*` macro with the wrong TPC index would silently secure the wrong register bit or write the wrong protection-bit block.
- `word_offset` is `u8`; the formula intentionally maps bits 7-11 of the register address into byte offsets 0..124. This relies on `PROT_BITS_OFFS` being `0xF80` and on register addresses being word-aligned within a 4 KB block.
- The mask construction assumes all listed registers for one write share the same protection-bit word. If a future register macro moves across a 128-byte boundary, OR-ing it into the current mask would protect the wrong bit word.
- Several protection writes use `~mask` without explicit width masking. Because `WREG32()` writes 32 bits, the intent is clear, but changing `mask` type or write width would be risky.
- In multiple arbiter groups, `pb_addr` is based on `*_ARB_CFG_0` or `*_ARB_MST_CHOISE_PUSH_OFST_23`, while `mask` starts at a different register such as `*_ARB_CFG_1` or `*_ARB_SLV_CHOISE_WDT`. This may be correct if the registers share a protection word, but it is a fragile manual invariant.
- LBW and HBW range definitions are hard-coded constants. The comments describe sizes and regions, but there is no runtime validation that the masks still match header constants such as `PSOC_SCRATCHPAD_SIZE` or `PCIE_FW_SRAM_SIZE`.
- `gaudi_init_security()` has no failure path. Any MMIO write failure or hardware sequencing issue would need to be handled below `WREG32()` or elsewhere.
- The empty `gaudi_ack_protection_bits_errors()` may be intentional for Gaudi, but callers expecting it to clear protection-bit errors would get no action.

## Unresolved Cross-Chunk References

- The beginning of `gaudi_init_tpc_protection_bits()` is outside this chunk, including TPC0 and most TPC1 protection-bit programming plus the local declarations.
- The implementations of `gaudi_pb_set_block()`, DMA/MME/NIC protection initialization, and the file-local range-register address arrays are outside this chunk.
- The call sites for `gaudi_init_security()` and `gaudi_ack_protection_bits_errors()` are outside this file range, so initialization timing and expectations for the empty ack function are not visible here.
- The hardware semantics of the range-register hit/base/mask registers and the exact meaning of AW/AR hit masks are inferred from comments and register names; full definitions are in hardware documentation or generated headers outside this chunk.
- The generated register headers define all `mmTPC*`, `mmMME*`, and range-register addresses, but this chunk does not prove that grouped registers share the protection-bit words assumed by the manual masks.

