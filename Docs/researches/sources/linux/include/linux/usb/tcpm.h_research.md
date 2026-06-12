# Research: sources/linux/include/linux/usb/tcpm.h

## Purpose
Defines the Type-C Port Manager low-level controller interface and event API.

## Important APIs/Data Structures
Enums define CC status, CC polarity, transmit status, and transmit type. Mux-state bits describe USB, DisplayPort, and inverted polarity. `struct tcpc_dev` is the controller callback table for initialization, VBUS/current/CC reads, CC/polarity/orientation/VCONN/VBUS/current-limit/PD RX/role/toggling control, PD transmit, BIST, FRS, auto-discharge, VSAFE0V, partner USB communication, contaminant checks, cable communication, and VCONN-swap policy. APIs register/unregister a `tcpm_port` and notify TCPM about VBUS, CC, FRS, sourcing VBUS, PD receive, transmit completion, hard reset, TCPC reset, clean-port, toggling, and error recovery events.

## Control Flow
A TCPC driver registers callbacks with TCPM. TCPM drives attach, role, power, and PD policy by invoking callbacks. Hardware interrupts call notification functions so TCPM can advance its state machines and policy decisions.

## Dependencies
Depends on Type-C class definitions, PD message definitions, bit operations, and controller-specific drivers.

## Integration Points
Integrates TCPCI or non-TCPCI port-controller hardware with Type-C role management, USB PD policy, mux/orientation control, power-supply negotiation, and contaminant/error recovery flows.

## Risks
Callbacks have nuanced optional/mandatory status; missing VBUS, CC, or PD callbacks break state machines. Event ordering matters for attach/detach and PR/DR/VCONN swaps. Power and auto-discharge thresholds are safety-sensitive.

## Test/Build Signals
Signals include TCPM port registration, CC attach/detach, source/sink role negotiation, PD message RX/TX completion, hard reset, FRS, contaminant recovery, VCONN swap discovery, and role-swap timeouts.
