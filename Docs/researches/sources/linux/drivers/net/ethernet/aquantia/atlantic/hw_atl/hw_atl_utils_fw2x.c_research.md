# Research: sources/linux/drivers/net/ethernet/aquantia/atlantic/hw_atl/hw_atl_utils_fw2x.c

## Purpose
This file implements the Atlantic firmware 2.x operations table used by the common Aquantia hardware layer. It translates driver requests for link state, link speed, flow control, EEE, Wake-on-LAN, PTP, MACsec firmware messages, SMBus module EEPROM reads, and firmware statistics into MPI register writes, mailbox downloads, and RPC/config-memory transactions.

## Important APIs/Data Structures
The exported object is `aq_fw_2x_ops`, a `struct aq_fw_ops` instance consumed through `self->aq_fw_ops`. Local request formats include `fw2x_msg_wol_pattern` and `fw2x_msg_wol`; external data formats include `hw_atl_utils_mbox`, `hw_atl_utils_fw_rpc`, `hw_fw_request_iface`, `macsec_msg_fw_request`, `macsec_msg_fw_response`, and `smbus_request`. Key helpers are `aq_fw2x_set_link_speed`, `aq_fw2x_set_state`, `aq_fw2x_update_link_status`, `aq_fw2x_update_stats`, `aq_fw2x_send_fw_request`, `aq_fw2x_send_macsec_req`, and `aq_fw2x_read_module_eeprom`.

## Control Flow
Initialization polls the firmware MPI mailbox and RPC address registers, then fetches the firmware settings address. Most commands update `HW_ATL_FW2X_MPI_CONTROL_ADDR` or `HW_ATL_FW2X_MPI_CONTROL2_ADDR`; commands needing firmware acknowledgment toggle a capability/status bit and poll the paired state register. Statistics and PHY temperature follow this toggle-and-poll pattern before reading mailbox data. WoL optionally writes an RPC offload structure before setting sleep-proxy bits. MACsec and SMBus requests write config memory, toggle the relevant capability bit, poll firmware completion, then read response data from the RPC area.

## Dependencies
The code depends on `aq_hw_read_reg`, `aq_hw_write_reg`, firmware download/write helpers from `hw_atl_utils`, low-level register constants from `hw_atl_llh`, NIC configuration in `aq_nic_cfg_s`, and Linux polling helpers from `readx_poll_timeout_atomic`. MACsec support depends on firmware capability `CAPS_LO_MACSEC`; module EEPROM reads depend on `CAPS_LO_SMBUS_READ`.

## Integration Points
The ops table is selected by the Atlantic hardware utility layer for firmware 2.x or 3.x compatible devices. Higher layers call it through `aq_hw_s->aq_fw_ops`, while `hw_atl_b0` and common `aq_nic` paths consume the resulting link status, flow-control status, counters, and feature controls.

## Risks
The register toggle protocol is timing-sensitive; missed acknowledgments return timeout errors and can leave firmware state partially updated. Some features are gated only by firmware version or capability bits, so incorrect capability reporting can expose unsupported controls. MACsec and SMBus response parsing assumes firmware writes the expected RPC layout. MAC address loading from efuse returns zeroed data if the efuse address is zero.

## Test/Build Signals
Build coverage comes from compiling the Atlantic driver with firmware 2.x support. Runtime signals include successful firmware init polling, link speed updates, non-timeout statistics refresh, valid PHY temperature reads, WoL resume behavior, MACsec request return codes, and EEPROM reads on devices advertising SMBus support.
