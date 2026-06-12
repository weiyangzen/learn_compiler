# Research: sources/linux/drivers/net/wireless/realtek/rtw88/bf.h

## Purpose

`bf.h` declares the beamforming register constants, parameter structures, public functions, and chip-op wrappers used by `rtw88` beamformee support. It is the interface between generic beamforming code in `bf.c`, chip-specific operations in `rtw_chip_info->ops`, and other core paths that notify association, disassociation, MU group changes, PHY init, and CSI rate updates.

## Important APIs and Data Structures

- Register constants cover TXBF control, associated beamformer info slots, CSI report parameters, sounding protocol control, MU TX control, MU GID/user position tables, CSI rate selection, and WMAC MU beamforming controls.
- Bit masks define beamforming protocol control fields, MU retry/table validity fields, CSI rate bits, RX filter bits for beamforming action frames, and MU-MIMO enablement.
- `enum csi_rsc` selects CSI bandwidth source: primary 20 MHz, follow RX packet bandwidth, or duplicate mode.
- `enum csi_seg_len` selects CSI segment length: 4K, 8K, or 11K.
- `struct cfg_mumimo_para` carries MU-MIMO sounding status, grouping bitmap, MU TX enable flag, GID membership tables, and user position tables.
- `struct mu_bfer_init_para` carries MU beamformer MAC address, partial AID, CSI parameters, local AID, and CSI length selector.
- Public APIs include association/disassociation handlers, SU/MU beamformee enable/remove helpers, MU GID table programming, PHY initialization, sounding configuration, and CSI rate selection.
- Inline wrappers `rtw_chip_config_bfee`, `rtw_chip_set_gid_table`, and `rtw_chip_cfg_csi_rate` call optional chip operations when present.

## Control Flow

The header supports this flow:

1. Association code calls `rtw_bf_assoc`; disassociation code calls `rtw_bf_disassoc`.
2. Generic code determines beamforming role and then delegates final chip-specific enable/disable to `rtw_chip_config_bfee`.
3. Chip-specific callbacks can call exported helpers such as `rtw_bf_enable_bfee_su`, `rtw_bf_enable_bfee_mu`, `rtw_bf_remove_bfee_su`, and `rtw_bf_remove_bfee_mu`.
4. MU group updates flow through `rtw_bf_set_gid_table`, which can delegate through `rtw_chip_set_gid_table`.
5. PHY bring-up calls `rtw_bf_phy_init` to seed MU and CSI hardware defaults.
6. CSI rate adaptation can use `rtw_bf_cfg_csi_rate` directly or through the chip wrapper.

## Dependencies

- Depends on `struct rtw_dev`, `struct rtw_vif`, `struct rtw_bfee`, `struct ieee80211_vif`, and `struct ieee80211_bss_conf` definitions from other `rtw88` headers.
- Depends on `enum rtw_trx_desc_rate` descriptor rate values.
- Depends on Linux bit helpers such as `BIT` and `GENMASK`.
- Uses `ETH_ALEN` for beamformer address storage.
- Chip integration depends on optional callbacks in `rtwdev->chip->ops`.

## Integration Points

- Included by `bf.c` and any code that needs to invoke beamforming lifecycle functions.
- Register definitions are consumed by `bf.c` hardware programming routines.
- Chip-op wrappers let chip implementations customize how beamformee configuration and CSI rate policy are applied.
- The API integrates with mac80211 association state and VHT MU group data through `ieee80211_bss_conf`.

## Risks

- Register constants and bit masks are hardware-specific; incorrect values can silently break sounding, CSI reports, or MU group programming.
- Inline chip wrappers only check for callback presence, not for valid `rtwdev`, `chip`, or `ops` pointers.
- `struct cfg_mumimo_para` assumes fixed membership and position table sizes matching mac80211 MU group arrays used in `bf.c`.
- CSI rate and sounding behavior can be chip-specific; generic helpers must stay aligned with chip operations.

## Test and Build Signals

- Build signal: `bf.c` and chip-specific beamforming users compile with the prototypes and register macros.
- Runtime signals include successful 5 GHz association with VHT beamformer APs, correct SU/MU beamformee role selection, no warnings on missing station lookup, and valid CSI report exchange.
- MU-MIMO coverage should include GID membership updates and disassociation cleanup.
- Hardware register tracing or debug logs under the beamforming debug mask can confirm enable/remove and CSI rate decisions.

