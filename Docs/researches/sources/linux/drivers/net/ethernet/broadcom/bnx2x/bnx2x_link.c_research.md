# Research: sources/linux/drivers/net/ethernet/broadcom/bnx2x/bnx2x_link.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_c106039deaab_0001: lines 1-8683
- chunk_be822f7be7bf_0002: lines 8684-14065

## Synthesized Findings

### chunk_c106039deaab_0001 lines 1-8683

# Chunk Research: chunk_c106039deaab_0001

Source path: `sources/linux/drivers/net/ethernet/broadcom/bnx2x/bnx2x_link.c`
Line range: 1-8683

## Scope

This chunk is the opening and majority of Broadcom/QLogic bnx2x link-management implementation. It defines local register helper routines, link-flap avoidance checks, GPIO/EPIO pin handling, ETS/PFC programming, EMAC/BMAC/UMAC/XMAC setup, CL22/CL45 MDIO access, EEE setup and resolution, internal SerDes/XGXS/Warpcore configuration, link status synchronization, interrupt-driven link update, and the beginning of external PHY and SFP+ module support through the first line of `bnx2x_sfp_module_detection`.

The chunk is executable driver code, not a declaration-only header. It directly mutates device registers, PHY registers, shared-memory mailboxes, SFP module power/laser pins, and `link_params`/`link_vars` fields.

## APIs and Entry Points

- Public or externally visible functions defined in this range:
  - `bnx2x_ets_disabled()`, `bnx2x_ets_e3b0_config()`, `bnx2x_ets_bw_limit()`, and `bnx2x_ets_strict()` configure traffic-class arbitration and ETS/WFQ/strict-priority state.
  - `bnx2x_update_pfc()` applies PFC/pause state to NIG and the active MAC.
  - `bnx2x_phy_read()` and `bnx2x_phy_write()` expose CL45 PHY register access by PHY address.
  - `bnx2x_link_status_update()` synchronizes driver `link_vars` from MCP/shared-memory link status.
  - `bnx2x_get_ext_phy_fw_version()` formats external PHY firmware/SPIROM versions.
  - `bnx2x_set_led()` programs internal/external PHY LEDs and NIG/EMAC LED registers.
  - `bnx2x_test_link()` probes physical link state directly from internal and external PHYs.
  - `bnx2x_link_update()` is the main link-interrupt path that reads PHY status, selects active media, programs MAC/PBF/NIG state, updates MCP shared memory, and reports AFEX link changes.
  - `bnx2x_ext_phy_hw_reset()` toggles the common external PHY reset GPIO.
  - `bnx2x_read_sfp_module_eeprom()` is the public SFP EEPROM reader used by ethtool and internal SFP logic.

- Important static callbacks and helpers later referenced through `struct bnx2x_phy` callback fields:
  - Internal PHY/Warpcore: `bnx2x_warpcore_config_init()`, `bnx2x_warpcore_read_status()`, `bnx2x_warpcore_link_reset()`, `bnx2x_set_warpcore_loopback()`, `bnx2x_xgxs_config_init()`, `bnx2x_link_settings_status()`, `bnx2x_int_link_reset()`.
  - External PHYs visible in this chunk: `bnx2x_8073_config_init()`, `bnx2x_8073_read_status()`, `bnx2x_8073_link_reset()`, `bnx2x_8705_config_init()`, `bnx2x_8705_read_status()`, and `bnx2x_8727_specific_func()`.
  - SFP helpers: `bnx2x_sfp_set_transmitter()`, `bnx2x_get_edc_mode()`, `bnx2x_verify_sfp_module()`, `bnx2x_wait_for_sfp_module_initialized()`, `bnx2x_power_sfp_module()`, and limiting-mode setters for BCM8726/8727/Warpcore.

- Local macro API:
  - `CL22_WR_OVER_CL45()` and `CL22_RD_OVER_CL45()` map Clause 22 bank/register accesses through the PHY default CL45 MDIO device.
  - Shortcut macros alias NIG interrupt bits, GP speed encodings, link-status speed encodings, SFP EEPROM offsets, EDC modes, ETS constants, and Warpcore TX tap/driver encodings.

## Control Flow

- Early setup helpers perform read-modify-write register operations:
  - `bnx2x_bits_en()` and `bnx2x_bits_dis()` read a GRC register, set or clear bits, write the result, and return it.
  - `bnx2x_check_lfa()` validates link-flap-avoidance eligibility by comparing requested link configuration against MFW-saved LFA fields and EEE state. It clears a DCC-related no-LFA marker before returning a failure code.
  - GPIO/EPIO helpers translate board pin configuration values into `bnx2x_set_gpio()`, `bnx2x_get_gpio()`, or MCP GP output/input register accesses.

- ETS/PFC control is split by chip generation and hardware block:
  - E2/E3A0 uses older NIG/PBF arbitration register layouts. E3B0 uses separate NIG and PBF per-COS maps, credit weights, credit upper bounds, strict priority bitmaps, and BW validation.
  - `bnx2x_ets_e3b0_config()` validates the number of COS entries, computes total BW, programs BW weights and strict priority ordering, then maps COS entries to WFQ or strict clients.
  - PFC updates first modify shared-memory link status, then update NIG/BRB pause/PFC routing, and finally touch XMAC/BMAC/EMAC registers only if link is currently up.

- MAC programming follows speed and chip-family decisions:
  - E3/Warpcore links use UMAC below 10G and XMAC at 10G or above.
  - E1/E2 links use EMAC below 10G and BMAC at 10G.
  - Link-down flow disables LEDs, drains NIG egress, disables EMAC or XMAC/UMAC RX/TX, clears EEE active bits, and writes the down status to shared memory.
  - Link-up flow sets link status bits, chooses and enables the MAC, programs PBF on E1, enables EEE LPI assertion when negotiated and requested, updates MCP/shared-memory status, and checks half-open connections for PHYs with TX-error detection.

- MDIO and sideband access:
  - CL22 access temporarily clears `EMAC_MDIO_MODE_CLAUSE_45`, issues a command, polls up to 50 times, restores mode, and returns `-EFAULT` on timeout.
  - CL45 access issues an address phase and a data phase, with E3/E2 workaround flags (`FLAGS_MDC_MDIO_WA*`, `FLAGS_DUMMY_READ`) altering MDIO clock/status behavior.
  - E3 BSC/I2C access selects the SFP I2C mux pins, programs MCP IMC command registers, polls with 10 ms timeouts, and reads up to four 32-bit data registers with big-endian adjustment.

- EEE flow:
  - `bnx2x_eee_initial_config()` records supported/requested EEE bits in `vars->eee_status` and programs the idle timer from either override bits or NVRAM power mode.
  - `bnx2x_eee_advertise()` writes local EEE advertisement and marks advertised modes in shared-memory status.
  - `bnx2x_eee_an_resolve()` compares local and link-partner EEE advertisements and marks EEE active only when the negotiated EEE capability matches the current link speed.

- Internal PHY flow:
  - SerDes/XGXS setup resets internal cores, sets AER/lane mapping, computes IEEE pause advertisement, selects SGMII versus XGXS mode, and configures CL37/CL73/BAM or forced speeds.
  - Warpcore setup determines lane from path/port swap registers, configures KR/KR2/XFI/SFI/SGMII/DXGXS modes based on shared hardware config and requested speed, handles 20G dual-lane modes, sets TX FIR/driver values, and starts/stops KR2 link-attribute synchronization.
  - Warpcore runtime recovery periodically resets a KR lane and restarts autoneg while `vars->rx_tx_asic_rst` retries remain.

- Link state flow:
  - `bnx2x_link_status_update()` is a synchronization path from MCP shared memory into `vars`, media types, AEU mask, PFC feature flag, and link-attribute sync.
  - `bnx2x_link_initialize()` initializes the internal PHY first when needed, then initializes external PHYs according to media selection and loopback mode, and clears pending NIG status bits.
  - `bnx2x_link_update()` is the interrupt path. It reads all external PHY statuses into temporary `link_vars`, selects the active external PHY by `bnx2x_phy_selection()`, reads the internal PHY status, detects internal/external speed mismatches, optionally initializes the internal PHY after an external link-up, computes final `vars->link_up`, acknowledges NIG interrupt sources, updates hardware for up/down, increments `link_change_count`, and notifies firmware when AFEX support is enabled.

- External PHY/SFP flow in this chunk:
  - BCM8073/8727 shared ROM boot code resets embedded microcode, polls firmware version/message registers, and saves SPIROM version.
  - BCM8073 init powers the PHY, configures LASI, pause advertisement, polarity, BAM, 2.5G/10G advertisements, optional SNR workarounds, FEC advertisement, and autoneg restart. Its read-status path clears LASI/PCS statuses, applies XAUI and SNR workarounds, derives 1G/2.5G/10G line speed, resolves flow control, and marks link-partner capabilities.
  - BCM8705 init resets the PHY and writes PMA/WIS setup registers; status reads LASI, signal detect, and PMA status before reporting a 10G link.
  - SFP handling reads EEPROM via BCM8726, BCM8727/8722, or direct Warpcore/BSC paths, classifies copper/passive/active/1G/10G modules, updates media type in shared memory, asks firmware to verify module qualification, toggles TX laser and power pins, controls module-fault LEDs, and sets PHY limiting/EDC mode.

## State and Data Model

- `struct link_params` is the controlling input/state object. This chunk reads chip identity, port/path, shared-memory bases, `feature_config_flags`, `loopback_mode`, `multi_phy_config`, lane configuration, MAC address, EEE requested mode, per-link requested speed/duplex/flow-control arrays, and the `phy[]` array of internal/external PHY descriptors.
- `struct link_vars` is the live link result. This chunk writes `link_status`, `link_up`, `phy_link_up`, `phy_flags`, `line_speed`, `duplex`, `flow_ctrl`, `mac_type`, `eee_status`, `ieee_fc`, `aeu_int_mask`, `rx_tx_asic_rst`, and KR2 recovery/runtime fields.
- `struct bnx2x_phy` entries carry PHY type, address, MDIO controller base, default MDIO devad, supported/speed-cap masks, requested speed/duplex/flow control, media type, preemphasis arrays, callback pointers, flags, firmware version address, and format callback.
- Hardware state is mutated through `REG_RD`, `REG_WR`, `REG_RD_DMAE`, `REG_WR_DMAE`, `EMAC_RD`, `EMAC_WR`, CL22/CL45 MDIO helpers, GPIO helpers, and firmware commands. Important blocks include NIG, PBF, EMAC, BMAC, UMAC, XMAC, MCP IMC/BSC, MISC reset/LCPLL/CPMU, PMA/PCS/AN/WC PHY register spaces, and shared-memory regions.
- Shared firmware-visible state is updated in `shmem_region.port_mb[].link_status`, `dev_info.port_hw_config[].media_type`, `shmem2_region.eee_status[]`, `link_attr_sync[]`, and `link_change_count[]`.
- SFP module state is represented by EEPROM bytes, `phy->media_type`, `phy->req_line_speed`, `phy->flags & FLAGS_SFP_NOT_APPROVED`, `params->link_attr_sync` SFP compatibility bits, TX laser pins, power-disable pins, module-fault LED pins, and EDC/limiting-mode PHY registers.

## Dependencies

- Included headers: Linux kernel, errno, PCI, netdevice, delay, ethtool, mutex, plus local `bnx2x.h` and `bnx2x_cmn.h`. Many types and constants used here come indirectly from `bnx2x_link.h` and broader bnx2x register/shared-memory headers included by those local headers.
- Hardware access macros and helpers are external to this chunk: `REG_RD`, `REG_WR`, `REG_RD_DMAE`, `REG_WR_DMAE`, `EMAC_RD`, `EMAC_WR`, `SHMEM2_RD`, `SHMEM2_HAS`, `DP`, `netdev_err`, `bnx2x_set_gpio()`, `bnx2x_get_gpio()`, `bnx2x_fw_command()`, and chip predicates such as `CHIP_IS_E3B0()`, `USES_WARPCORE()`, `SINGLE_MEDIA_DIRECT()`, and `DUAL_MEDIA()`.
- Register constants are from bnx2x-generated hardware definitions: NIG, PBF, EMAC, BMAC, UMAC, XMAC, MCP, MISC, CPMU, MDIO PMA/PCS/AN/WC, shared hardware config, link status, EEE status, and port feature config.
- Link policy depends on firmware/NVRAM shared memory contracts for requested speed/duplex/flow-control, board pin mappings, SFP control pins, media type synchronization, optical-module verification support, and link-attribute sync.
- The callback model depends on `struct bnx2x_phy` initialization later in the file. This chunk defines many callback functions but does not yet show the static `phy_*` objects that bind them to PHY types.

## Risks

- Many routines program hardware with literal register values and timing delays. Incorrect ordering, missing readback, or changing constants can break link bring-up on specific PHY revisions.
- `bnx2x_bsc_read()` accepts `xfer_cnt` but then overwrites it with `16 - lc_addr`; callers rely on aligned reads and post-copy slicing. This is subtle and could surprise future changes.
- Several polling loops return `-EINVAL`, `-EFAULT`, or continue after logging. Error propagation is inconsistent; some callers ignore helper return values and continue hardware programming.
- `bnx2x_ets_e3b0_get_total_bw()` mutates requested BW from 0 to 1 to avoid a no-credit state, so the input configuration object is not purely read-only despite being treated as policy input.
- Active media selection in `bnx2x_link_update()` is sensitive to dual-PHY policy and can intentionally disable TX on the second PHY. A stale or wrong `multi_phy_config` can force link down or select the wrong external PHY.
- Flow-control resolution is split across internal, external, CL37, CL73, direct, and SGMII paths. Misclassified media or incomplete autoneg status can produce an incorrect `vars->flow_ctrl`.
- EEE state crosses NVRAM modes, driver override bits, PHY advertisements, CPMU registers, MAC EEE registers, and shared memory. A timer value of zero is valid for disabled EEE but invalid for forced LPI output mode.
- SFP module detection and verification can change `phy->req_line_speed` after initial requested settings, including forcing 1G for non-10G-compliant modules. Later code must re-read requested speed after SFP inspection.
- The chunk contains callbacks and forward calls to functions whose definitions are outside the requested range or later in the file. Local reasoning about those paths is incomplete at this boundary.
- The requested line range ends in the middle of the declaration of `bnx2x_sfp_module_detection`, so this chunk is not independently parseable as a complete C fragment.

## Unresolved Cross-Chunk References

- `bnx2x_sfp_module_detection()` begins at line 8683, but its parameters, body, return behavior, and callers' full effects continue after this chunk.
- Later SFP interrupt handling (`bnx2x_handle_module_detect_int()`), TX fault masking/detection, BCM8706/8726/8727 full config/read-reset logic, 848xx/54618SE/7101 PHY handlers, `phy_*` static callback tables, PHY population/probe/init/reset/common-init functions, periodic link maintenance, fan failure detection, and final half-open/SFP fault/KR2 recovery routines are outside this range.
- The forward declaration `bnx2x_check_half_open_conn()` is used in `bnx2x_update_link_up()` but its definition is outside this chunk, so the exact remote-fault/half-open policy is unresolved here.
- The Warpcore/SFP helpers in this chunk call `bnx2x_sfp_module_detection()` before its body is visible, so module approval, EDC application, transmitter behavior, and error handling are only partially visible.
- `bnx2x_phy_selection()` is called in initialization and link-update media selection but is defined later in the file; only its expected selection enum values are inferable here.
- Static `struct bnx2x_phy` instances that assign this chunk's callbacks are outside the range, so exact PHY type-to-callback binding must be confirmed in a later chunk.


### chunk_be822f7be7bf_0002 lines 8684-14065

# Chunk Research: chunk_be822f7be7bf_0002

Source path: `sources/linux/drivers/net/ethernet/broadcom/bnx2x/bnx2x_link.c`
Line range: 8684-14065

## Scope

This chunk is the final, large tail slice of `bnx2x_link.c`. It starts inside the SFP module-detection helper and continues through external PHY implementations, static PHY descriptors, PHY population/probing, link initialization and reset APIs, common multi-port PHY initialization, periodic link fault checks, and module-absent interrupt setup. There is no following chunk for this file; line 14065 is the file end.

The code is hardware-facing driver logic. Most operations are register reads/writes through `REG_RD`, `REG_WR`, MDIO Clause 45/Clause 22 helpers, GPIO helpers, NIG/MAC control helpers, and shared-memory mailbox updates.

## APIs And Data Defined

Externally visible functions in this chunk:

- `bnx2x_handle_module_detect_int(struct link_params *params)` handles SFP module-present/module-absent interrupts and reconfigures Warpcore SFI on E3 when a newly detected module changes constraints.
- `bnx2x_sfx7101_sp_sw_reset(struct bnx2x *bp, struct bnx2x_phy *phy)` issues a self-clearing SFX7101 special software reset.
- `bnx2x_phy_selection(struct link_params *params)` maps configured PHY selection through the multi-PHY swapped bit.
- `bnx2x_phy_probe(struct link_params *params)` populates `params->phy[]`, derives default requested speed/flow-control settings, updates media-type shared memory, and sets `params->num_phys`.
- `bnx2x_set_rx_filter(struct link_params *params, u8 en)` opens or closes NIG-to-BRB ingress filters.
- `bnx2x_phy_init(struct link_params *params, struct link_vars *vars)` is the main link bring-up path, including link-flap avoidance, loopback special cases, MAC/PHY initialization, interrupt enabling, and management/EEE status updates.
- `bnx2x_link_reset(struct link_params *params, struct link_vars *vars, u8 reset_ext_phy)` is the full link-down/reset path for MAC, NIG, LEDs, internal PHY, and optionally external PHYs.
- `bnx2x_lfa_reset(struct link_params *params, struct link_vars *vars)` performs a reduced reset path for link-flap avoidance when possible.
- `bnx2x_common_init_phy(struct bnx2x *bp, u32 shmem_base_path[], u32 shmem2_base_path[], u32 chip_id)` performs one-time, port-pair external PHY initialization.
- `bnx2x_period_func(struct link_params *params, struct link_vars *vars)` runs periodic link maintenance: half-open detection, E3 KR2 workaround, over-current checks, Warpcore runtime config, and SFP TX-fault tracking.
- `bnx2x_fan_failure_det_req(struct bnx2x *bp, u32 shmem_base, u32 shmem2_base, u8 port)` reports whether any external PHY requests fan-failure detection.
- `bnx2x_hw_reset_phy(struct link_params *params)` disables link management/interrupts, invokes per-PHY hardware reset callbacks, and clears reset PHY descriptors to `phy_null`.
- `bnx2x_init_mod_abs_int(struct bnx2x *bp, struct link_vars *vars, u32 chip_id, u32 shmem_base, u32 shmem2_base, u8 port)` configures GPIO/AEU routing for SFP module-absent interrupts.

Major static helper groups:

- SFP/module fault logic: chunk-local tail of `bnx2x_sfp_module_detection`, `bnx2x_sfp_mask_fault`, `bnx2x_8727_handle_mod_abs`, `bnx2x_sfp_tx_fault_detection`.
- BCM8706/8726/8727 handlers: config init, status reads, loopback/reset, speed selection, LED handling, and common pair initialization.
- BCM8481/84823/84833/84834/84858 handlers: SPI-ROM version saving, LED programming, common copper advertisement setup, firmware mailbox command handlers, pair-swap config, reset GPIO mapping, EEE enable/disable, status reads, version formatting, reset, and LED modes.
- BCM54618SE handlers: LED interrupt setup, copper advertisement/EEE setup, reset, status reads, and 1G loopback configuration.
- SFX7101 handlers: loopback, init, status read, firmware version formatting, software/hardware reset, and LED control.
- PHY population and defaults: `bnx2x_populate_preemphasis`, `bnx2x_get_ext_phy_config`, `bnx2x_populate_int_phy`, `bnx2x_populate_ext_phy`, `bnx2x_populate_phy`, `bnx2x_phy_def_cfg`.
- Loopback bring-up helpers for BMAC, EMAC, XMAC, UMAC, XGXS, and external PHY loopback.
- Link-flap avoidance helpers: `bnx2x_avoid_link_flap`, `bnx2x_cannot_avoid_link_flap`.
- Common external PHY init helpers: `bnx2x_8073_common_init_phy`, `bnx2x_8726_common_init_phy`, `bnx2x_get_ext_phy_reset_gpio`, `bnx2x_8727_common_init_phy`, `bnx2x_84833_common_init_phy`, `bnx2x_ext_phy_common_init`.
- Periodic diagnostic helpers: `bnx2x_check_over_curr`, `bnx2x_analyze_link_error`, `bnx2x_check_half_open_conn`, `bnx2x_kr2_recovery`, `bnx2x_check_kr2_wa`.

Static data defined:

- `phy_null`, `phy_serdes`, `phy_xgxs`, `phy_warpcore`, `phy_7101`, `phy_8073`, `phy_8705`, `phy_8706`, `phy_8726`, `phy_8727`, `phy_8481`, `phy_84823`, `phy_84833`, `phy_84834`, `phy_84858`, and `phy_54618se`.
- These `const struct bnx2x_phy` templates define PHY type, default address/devad placeholders, capability bitmasks, media type, flags, and callback vectors used by `bnx2x_populate_int_phy()` and `bnx2x_populate_ext_phy()`.

## Control Flow

The SFP detection path starts with the tail of `bnx2x_sfp_module_detection`: it enables and powers the transmitter/module, reads EDC mode, verifies module approval, drives the module fault LED, optionally powers down or disables the TX laser depending on option-module enforcement policy, and sets limiting/LRM mode. `bnx2x_handle_module_detect_int()` chooses INT_PHY on E3 or EXT_PHY1 otherwise, reads MOD_ABS GPIO config, samples GPIO state, powers modules on insertion, waits for initialization, calls SFP detection, and on initialized E3 links briefly resets/reprograms Warpcore SFI if the lane is out of reset. On removal it re-arms GPIO polarity and marks `phy->media_type = ETH_PHY_NOT_PRESENT`.

BCM8706/8726/8727 flow is callback-driven through the static PHY descriptors. The common 8706/8726 status helper clears RX/LASI state, masks or unmasks TX-fault LASI based on current fault state, checks PMA/PCS/AN status, sets 1G or 10G speed, resolves flow control, and records 10G faults. 8706 init performs GPIO/reset, optional RX equalizer preemphasis, forced 10G or 1G AN setup, SPI-ROM version save, and a GPIO0 TX-laser low-power workaround. 8726 init performs MDIO reset, external ROM boot, module detection, speed-specific LASI/AN programming, optional TX preemphasis, and has a status wrapper that suppresses link if TX is disabled. 8727 init waits reset, invokes a PHY-specific init callback from an earlier chunk, programs MOD_ABS/OPTXLOS behavior, enables PMD transmit and module power, clears status, configures speed, applies preemphasis, and handles a TX-laser GPIO0 power workaround.

BCM8727 status is more event-driven. It returns early when LASI is disabled, clears RX alarm/LASI/MSGOUT state, checks over-current through 8727 GPIO0 unless NOC mode is set, powers down the module on power fault, dispatches MOD_ABS handling when bit 5 is set, enables TX laser for approved SFPs, reads speed/link bits, resolves flow control, records 10G faults, and power-gates the XAUI side on dual-media 1G when link is down.

BCM848xx/848x3 flow configures copper PHYs. Common config initializes LED/latch behavior, clears forced PMA control, programs 1G/100M/10M advertisements from requested speed/capability masks, handles forced 10/100 modes, writes legacy AN control where safe for the PHY generation, and enables or disables 10GBase-T advertisement. The 84833/84858 firmware command helpers serialize commands through mailbox status/data/command registers with polling. `bnx2x_848x3_config_init()` performs MDIO/GPIO reset, optional internal XGXS programming for BCM84823, detects 84858 hardware behind another type, configures dual-media copper/fiber priority via `bnx2x_phy_selection()`, applies pair-swap and AutogrEEEn/EEE settings, optional CMS, jumbo-related 1G settings, and exits super-isolate mode.

BCM54618SE flow uses Clause 22 registers. Init drives an E3 reset pin high, resets the GPHY, sets LED4 as interrupt, flips fiber signal-detect polarity, programs pause and speed advertisements, handles forced 10/100 and Auto-MDIX, configures 1G EEE or legacy Auto-GrEEEn, and writes final AN control. Its status path reads auxiliary status and interrupt status, decodes 10/100/1000 speed and duplex, updates AN/parallel-detect/link-partner capability bits, resolves flow control, and resolves EEE when applicable.

SFX7101 flow is simpler 10GBase-T logic. Init powers and resets the external PHY, enables LASI and LED behavior, restarts AN, and saves a four-byte firmware version. Status reads clear LASI/PMA sticky state twice, treats PMA status bit 2 as link up, sets 10G full duplex, resolves 10G AN and flow control, and records link-partner 10G capability.

PHY probing begins in `bnx2x_phy_probe()`. It iterates INT_PHY through external PHY slots, accounts for swapped external PHY ordering, calls `bnx2x_populate_phy()`, stops on NOT_CONN, applies feature flags that disable remote fault detection or add MDC/MDIO workarounds, writes initial media type into shared memory, derives per-PHY requested speed/flow-control defaults from shmem, and increments `params->num_phys`. A probe failure attempts to null PHY descriptors, but the visible loop body assigns `*phy = phy_null` using the last `phy` pointer rather than indexing each slot.

`bnx2x_phy_init()` resets `link_vars`, marks `params->link_flags = PHY_INITIALIZED`, opens RX filters, updates link count, and tries link-flap avoidance. If avoidance is possible, `bnx2x_avoid_link_flap()` synchronizes current link state, runs PHY-specific init callbacks and SFP verification for diagnostics, reenables the active MAC, updates LFA counters/reason bits, clears NIG drain, and reenables interrupts. If avoidance is not possible, `bnx2x_cannot_avoid_link_flap()` resets link and stores requested link parameters into the LFA shared-memory area. Normal initialization then disables attentions, initializes EMAC, sets PFC status, validates `num_phys`, calls `set_phy_vars()`, chooses loopback or normal path, initializes/deasserts link, sleeps, enables link interrupts, and updates management plus EEE shared status.

`bnx2x_link_reset()` clears management link/EEE status, disables attentions, enables NIG drain, disables MAC/NIG ingress/egress paths according to chip generation, turns LED off, optionally invokes external PHY `link_reset` callbacks and clears latch interrupts for `FLAGS_REARM_LATCH_SIGNAL`, resets the internal PHY, soft-resets BMAC or XMAC/NIG state, and clears `vars->link_up` and `vars->phy_flags`.

Common PHY init is separate from per-port link init. `bnx2x_common_init_phy()` sets MDIO clocks, enables EPIO on E3, skips if port 0 already has a saved external PHY firmware version, and dispatches each external PHY slot by type. 8073 and 8727 common init reset/program both ports, account for E1x versus E2/E3 shmem path layout, disable attentions, boot external ROM firmware, and disable TX. 8726 common init enables module-detect GPIO events, resets both ports, and sets fault LEDs. 84833-family common init pulses reset GPIOs for both paths.

Periodic flow in `bnx2x_period_func()` first finds the first PHY with `FLAGS_TX_ERROR_CHECK` and checks half-open/remote-fault status. On E3 it also runs KR2 disable/recovery logic, over-current protection, Warpcore runtime reconfiguration when `vars->rx_tx_asic_rst` is set, and SFI SFP TX-fault detection or cleanup.

## State And Data Effects

Key mutable in-memory state:

- `params->phy[]` receives copies of static descriptor templates plus populated address, MDIO controller, preemphasis, version address, capabilities, flags, requested speed, requested duplex, and requested flow control.
- `params->num_phys`, `params->link_flags`, `params->link_attr_sync`, `params->multi_phy_config`, `params->req_*[]`, `params->speed_cap_mask[]`, `params->eee_mode`, and `params->lfa_base` control link setup and LFA behavior.
- `vars->link_status`, `vars->eee_status`, `vars->phy_link_up`, `vars->link_up`, `vars->line_speed`, `vars->duplex`, `vars->flow_ctrl`, `vars->mac_type`, `vars->phy_flags`, `vars->check_kr2_recovery_cnt`, `vars->periodic_flags`, `vars->aeu_int_mask`, and `vars->rx_tx_asic_rst` are reset or updated across init, status, reset, and periodic paths.
- Per-PHY flags such as `FLAGS_NOC`, `FLAGS_SFP_NOT_APPROVED`, `FLAGS_FAN_FAILURE_DET_REQ`, `FLAGS_TX_ERROR_CHECK`, `FLAGS_REARM_LATCH_SIGNAL`, `FLAGS_EEE`, `FLAGS_WC_DUAL_MODE`, and MDC/MDIO workaround flags alter behavior.

Hardware/shared state effects:

- Writes many MDIO Clause 45/22 PHY registers for PMA/PCS/AN/XS/CTL devices, including reset, LASI, PMA status/control, 10GBase-T AN, legacy MII AN, LED masks, firmware mailboxes, power-down, GPIO, media-priority, pair-swap, EEE, and loopback registers.
- Writes chip registers for NIG interrupt masks, latch controls, NIG drain, EMAC/BMAC/XMAC/UMAC enable/reset paths, BRB filters, GPIO event enable, GPIO input/output levels, EPIO, MDIO clocks, and AEU routing.
- Updates shared memory fields including external PHY firmware versions, `port_hw_config[].media_type`, `port_hw_config[].aeu_int_mask`, management `link_status`, EEE status, link attributes, and LFA requested-parameter/counter/reason fields.
- Controls optical module power, SFP TX laser/transmitter state, module fault LEDs, E3 module fault LED, and Warpcore SFI/KR2 runtime behavior.

## Dependencies

This chunk depends heavily on functions and macros defined earlier in the same file or related driver headers:

- Low-level accessors: `REG_RD`, `REG_WR`, `REG_RD_DMAE`, `bnx2x_cl45_read/write`, `bnx2x_cl45_read_or_write`, `bnx2x_cl45_read_and_write`, `bnx2x_cl22_read/write`, `CL22_WR_OVER_CL45`.
- GPIO/pin helpers: `bnx2x_set_gpio`, `bnx2x_get_gpio`, `bnx2x_set_gpio_int`, `bnx2x_set_mult_gpio`, `bnx2x_set_cfg_pin`, `bnx2x_get_cfg_pin`, `bnx2x_get_mod_abs_int_cfg`.
- PHY/link helpers from earlier chunks: `bnx2x_power_sfp_module`, `bnx2x_get_edc_mode`, `bnx2x_verify_sfp_module`, `bnx2x_set_sfp_module_fault_led`, `bnx2x_set_limiting_mode`, `bnx2x_wait_for_sfp_module_initialized`, `bnx2x_set_mdio_emac_per_phy`, `bnx2x_set_aer_mmd`, `bnx2x_wait_reset_complete`, `bnx2x_ext_phy_hw_reset`, `bnx2x_save_bcm_spirom_ver`, `bnx2x_save_spirom_version`, `bnx2x_ext_phy_set_pause`, `bnx2x_ext_phy_resolve_fc`, `bnx2x_ext_phy_10G_an_resolve`, `bnx2x_link_status_update`, `bnx2x_link_initialize`, `set_phy_vars`.
- MAC/link helpers from earlier chunks: `bnx2x_emac_init`, `bnx2x_emac_enable`, `bnx2x_emac_program`, `bnx2x_bmac_enable`, `bnx2x_set_bmac_rx`, `bnx2x_xmac_enable`, `bnx2x_umac_enable`, `bnx2x_set_xmac_rxtx`, `bnx2x_set_umac_rxtx`, `bnx2x_set_xumac_nig`, `bnx2x_link_int_enable`, `bnx2x_set_led`, `bnx2x_sync_link`, `bnx2x_notify_link_changed`, `bnx2x_update_mng`, `bnx2x_update_mng_eee`, `bnx2x_update_link_attr`.
- Warpcore/E3 helpers from earlier chunks: `bnx2x_warpcore_reset_lane`, `bnx2x_warpcore_config_sfi`, `bnx2x_warpcore_config_init`, `bnx2x_warpcore_read_status`, `bnx2x_warpcore_link_reset`, `bnx2x_warpcore_hw_reset`, `bnx2x_warpcore_get_sigdet`, `bnx2x_get_warpcore_lane`, `bnx2x_warpcore_enable_AN_KR2`, `bnx2x_warpcore_restart_AN_KR`, `bnx2x_disable_kr2`, `bnx2x_warpcore_power_module`, `bnx2x_warpcore_config_runtime`.
- EEE helpers from earlier chunks: `bnx2x_eee_has_cap`, `bnx2x_eee_initial_config`, `bnx2x_eee_calc_timer`, `bnx2x_eee_advertise`, `bnx2x_eee_disable`, `bnx2x_eee_an_resolve`.
- Register definitions and shared-memory layouts from bnx2x headers: `struct shmem_region`, `struct shmem2_region`, `struct shmem_lfa`, `PORT_HW_CFG_*`, `PORT_FEATURE_*`, `LINK_STATUS_*`, `SHMEM_EEE_*`, `NIG_*`, `MISC_*`, `MDIO_*`, and chip-generation macros such as `CHIP_IS_E1x`, `CHIP_IS_E2`, `CHIP_IS_E3`, `USES_WARPCORE`, `CHIP_REV`, `BP_PATH`.

## Risks And Invariants

- Hardware sequencing is critical. Many paths rely on exact reset, sleep, LASI-clear, GPIO-polarity, and firmware-mailbox polling order; reordering can lose module interrupts, leave PHY firmware unavailable, or cut packets during reset.
- Multiple helpers program both ports or both paths from one call. Common init for 8073/8727/84833 families intentionally resets paired PHYs and must keep E1x versus E2/E3 path/port mapping correct.
- SFP enforcement combines shmem policy, module approval state, LED state, TX laser state, and module power. A policy mismatch can either leave an unapproved optical module active or unnecessarily power down a valid module.
- `bnx2x_8727_read_status()` may power off a module and return link down on over-current; this protects hardware but has user-visible side effects and depends on correct NOC flag and GPIO interpretation.
- The 84833/84858 command handlers use bounded polling but return `-EINVAL` on timeout/error. Callers often log and continue for optional features, so failed pair-swap or EEE mailbox commands may leave reduced functionality rather than failing full link init.
- Static PHY descriptors are a central dispatch table. Incorrect capability flags or callback assignments affect probing, initialization, status reads, resets, LED control, fan-failure detection, and periodic fault checking.
- `bnx2x_populate_ext_phy()` limits 100M support for some BCM84833/84834 firmware versions using the saved raw version from shmem. If shmem is stale or uninitialized, advertised capabilities may be wrong.
- `bnx2x_phy_probe()` has a suspicious failure cleanup loop: it iterates `phy_index` but writes `*phy = phy_null` without updating `phy` inside the cleanup loop. This visible behavior may only clear the last populated slot.
- Link-flap avoidance intentionally preserves/reuses an existing link path when possible. Correctness depends on `bnx2x_check_lfa()` and LFA shmem state from earlier code; a false positive could skip necessary PHY reinitialization.
- Periodic fault analysis changes live link state, NIG drain, LEDs, management shmem, and notifications only when physical link is up. Consumers must preserve the `PHY_PHYSICAL_LINK_FLAG` invariant or error handling may be suppressed or over-applied.
- `bnx2x_init_mod_abs_int()` stores the computed AEU mask in `vars->aeu_int_mask` and shmem after applying port swap to GPIO port. Port-swap mistakes can route module-absent interrupts to the wrong function.

## Unresolved Cross-Chunk References

- The range begins mid-function at line 8684; the function signature and the early part of SFP module detection are in the preceding chunk. From visible body and call sites, this is the SFP module-detection helper used by 8726, 8727, and E3 module paths.
- Several callbacks referenced in static PHY descriptors are defined before this chunk, including XGXS/SerDes/Warpcore, BCM8073, BCM8705, common external reset, and PHY-specific 8727 functions.
- Helper definitions for MDIO, GPIO, LED, EEE, MAC, Warpcore, link status synchronization, management updates, and link-flap checking are outside this chunk and are required to understand exact register semantics.
- Public prototypes and external callers are not visible in this chunk. Likely callers live in other bnx2x driver files through the link-management API declared in `bnx2x_link.h` or related headers.
- Register constants and bit meanings are mostly not defined in this file slice; they come from bnx2x hardware headers and shared-memory definitions.
- There is no following source-code chunk for this file; the file ends at `bnx2x_init_mod_abs_int()`.

