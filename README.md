
# Campus Network (Packet Tracer)

A resilient small-campus design featuring:
- Dual-core L3 with HSRP (redundant default gateway)
- OSPF Area 0
- LACP EtherChannels
- DHCP services
- NAT to ISP on Edge Router
- Access-layer security (Port-Security, BPDU Guard, Storm-Control)

## Quick Start
1. Open `PacketTracer/campus-network.pkt` (add your file).
2. Apply configs from `configs/` to your devices (adjust interface IDs as needed).
3. Validate with:
   - `show standby brief`
   - `show ip ospf neighbor`
   - `show etherchannel summary`
   - `show ip nat translations`

## Repo Structure
```
campus-network/
├─ README.md
├─ docs/
│  └─ CaseStudy_LinkedIn.md
├─ configs/
│  ├─ CORE1.cfg
│  ├─ CORE2.cfg
│  ├─ EDGE-R1.cfg
│  └─ ACC1.cfg
├─ ip-plan.csv
└─ PacketTracer/
   └─ campus-network.pkt  (place your .pkt here)
```

## License
MIT
