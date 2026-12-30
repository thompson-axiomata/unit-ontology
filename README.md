## <img src="axiomata/mark.svg" width="26" alt="Thompson Axiomata logo"> Units of Measurement Ontology · Independent study guide

[Explore Units of Measurement Ontology in WebVOWL](https://webvowl.thompsonaxiomata.com/#uo-official) · [Explore the Atlas record](https://thompsonaxiomata.com/atlas/record/uo/) · [Publisher resource](https://obofoundry.org/ontology/uo.html)

2026-10-12 · UO developers. Release OWL. [Publisher download](https://raw.githubusercontent.com/bio-ontology-research-group/unit-ontology/5da8f423c8817986201f27bc26f7f66b2623de40/uo.owl)

<a href="axiomata/ontology-map.svg"><img src="axiomata/ontology-map.svg" alt="Units of Measurement Ontology (UO) architecture: domain"></a>

**[Starter kit](axiomata/README.md)**: load it into Oxigraph and run sample queries.

<p align="center"><a href="https://thompson-axiomata.github.io/unit-ontology/"><img src="https://raw.githubusercontent.com/thompson-axiomata/unit-ontology/axiomata-docs/webvowl.png" width="860" alt="WebVOWL graph of Units of Measurement Ontology, 32 of its best-connected classes"></a></p>

| | |
|---|---|
| **Documentation** | [Term reference with embedded WebVOWL](https://thompson-axiomata.github.io/unit-ontology/) · 573 classes, 0 properties |
| **Persistent IRI** | <http://purl.obolibrary.org/obo/uo.owl> ([OBO PURL](https://obofoundry.org/id-policy)) |
| **Thompson Axiomata namespace** | <https://thompsonaxiomata.com/ns/uo> |
| **Atlas record** | <https://thompsonaxiomata.com/atlas/record/uo/> |
| **License** | [CC BY 4.0](https://obofoundry.org/ontology/uo.html) |

Give a measurement an explicit unit class. Compare how UO and QUDT describe the same unit.

```mermaid
flowchart LR
    A["Module power"] -->|"has value"| B["400"]
    B -->|"has unit"| C["Watt"]
```

*Illustrative relationships in plain language. Consult the publisher for formal definitions and reuse terms.*

This Thompson Axiomata fork follows [bio-ontology-research-group/unit-ontology](https://github.com/bio-ontology-research-group/unit-ontology) at [`5da8f423c8`](https://github.com/bio-ontology-research-group/unit-ontology/commit/5da8f423c8817986201f27bc26f7f66b2623de40). The diagram, documentation and links are independent additions by [Thompson Axiomata](https://thompsonaxiomata.com/atlas/).

<p><img src="https://raw.githubusercontent.com/thompson-axiomata/unit-ontology/axiomata-docs/resources/brand-mark.svg" width="20" alt=""> Guide by <a href="https://thompsonaxiomata.com/about?utm_source=github&utm_medium=readme&utm_campaign=unit-ontology">Brent Alexander Thompson</a>, <a href="https://thompsonaxiomata.com/?utm_source=github&utm_medium=readme&utm_campaign=unit-ontology">Thompson Axiomata LLC</a> · <a href="https://thompsonaxiomata.com/services/ontology-development?utm_source=github&utm_medium=readme&utm_campaign=unit-ontology">Ontology development</a> · <a href="https://thompsonaxiomata.com/services/permanent-identifiers?utm_source=github&utm_medium=readme&utm_campaign=unit-ontology">Permanent identifiers</a> · <a href="https://learn.thompsonaxiomata.com/?utm_source=github&utm_medium=readme&utm_campaign=unit-ontology">Learn</a> · <a href="https://thompsonaxiomata.com/contact?utm_source=github&utm_medium=readme&utm_campaign=unit-ontology">Book a call</a></p>

---

# Unit Ontology: An ontology of units of measurements

The ontology is provided under a [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) license.

![Build Status](https://github.com/bio-ontology-research-group/unit-ontology/workflows/CI/badge.svg)

Description: An ontology of units of measurements

⚠️ UO is a community project that is being maintained by its users. If you use UO and need some changes in its contents (for example you need some new terms), the surest way of making the changes happen is to implement them yourself and to submit a pull request. There is no “UO core team” specifically in charge of meeting users’ requests.

More information can be found at http://obofoundry.org/ontology/uo

## Versions

### Stable release versions

The latest version of the ontology can always be found at:

http://purl.obolibrary.org/obo/uo.owl

(note this will not show up until the request has been approved by obofoundry.org)

### Editors' version

Editors of this ontology should use the edit version, [src/ontology/uo-edit.owl](src/ontology/uo-edit.owl)

## Contact

Please use this GitHub repository's [Issue tracker](https://github.com/bio-ontology-research-group/unit-ontology/issues) to request new terms/classes or report errors or specific concerns related to the ontology.

## Acknowledgements

This ontology repository was created using the [Ontology Development Kit (ODK)](https://github.com/INCATools/ontology-development-kit).
