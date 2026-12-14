# Process experiment: Simplified charters

Status: The Advisory Board plans to seek Advisory Committee review of a new Process Document provision to enable agile experimentation with new processes. To inform that review, the Advisory Board is making available several experiment descriptions to illustrate experiments. The primary purpose of this draft document is to give a sense of what the Advisory Board has in mind. However, the Advisory Board has found this proposal interesting enough to publish, and therefore also welcomes feedback on this document (via pull requests).

See [more about process experiments](README.md).

## Problem statement

One aspect of simplifying chartering and rechartering is the charter itself. We hear a number of challenges:

* The charter template changes, and it is time-consuming to update a charter that has barely changed to fit within a new template.
* Much of a charter is boilerplate, and that adds noise for reviewers

## Design considerations

* It should be easy to draft a charter for AC review.
* To make it easier for the AC to review charters, the most important information should be highlighted.
* Charter information that needs to be highlighted for an AC reviewer may be different from charter information that may be presented to a global audience after charter approval.
* Charter information that is **in scope for an AC review** (and thus subject for Formal Objections) should be limited to information that is necessary to enforce (non-operational) commitments and any information that is distinct in this charter (compared to boilerplate common to all charters).

## Organization of material

### Directly in a charter

The following information is required for a charter:

* Group name
* Mission statement
* Scope (related to patent commitments)
* Deliverables (related to patent commitments)
* Dependencies (related to review commitments)
* Any information that differs from boilerplate (where the charter overrides the default).
   * This might include text related to a Process Experiment.
   
### Boilerplate

Charter boilerplate will otherwise consist of static text in the charter template:

* Generic success criteria
* Generic coordination requirements (e.g., horizontal reviews)
* Generic participation requirements
* Generic communication requirements
* Decision policy
* Patent Policy and licensing information
* Link to governing Process Document

The Advisory Board, working with the W3C Staff, is responsible for maintaining the common charter provisions (boilerplate). Changes to these provisions take effect immediately for all existing groups, without requiring rechartering or individual AC review. Where an approved charter explicitly differs from a common provision, the charter-specific provision takes precedence, subject to the W3C Process Document. The current common provisions and their revision history are publicly available.

**Note**: It may be possible to experiment with some of these ideas (e.g., boilerplate that is included by reference) without running this as an experiment, as long as the regular requirements for chartering are met. Similarly, we could also just use markdown instead of HTML at review time.

### Not in the charter or boilerplate

Information related to group project management will be maintained elsewhere and outside of the charter boilerplate. This includes:

* Chair names
* Staff names and FTE commitments from W3C management
* Deliverable timelines
* Milestones are useful but there is precedent for a W3C Council overruling a FO around deliverable timelines in a charter.
* Mailing lists and other tools used by the group
* Charter history (although there should be a link to it from any charter)

## Tooling support

W3C staff should provide tooling to:

* Make it easy to provide that information in markdown without needing to worry about the latest templates.
* Make it easy to update that information (while maintaining revision history). 
* Make it easy to view the information as a “full charter” for those who wish to do so. A dynamically generated view will combine charter-specific information with the currently applicable boilerplate.

## Hypotheses

* People drafting charters will appreciate the simplicity and ability to focus on the most important information to share.
* AC Representatives will appreciate having less to review and with less noise.
* Separating charter-specific content from common governance provisions and operational information may reduce some need for rechartering and make it easier to update rules common to all groups.

## Affected Process Provisions

* 4.3. Content of a Charter
* 5.7. Advisory Committee Reviews and W3C Decisions because the Call for Review (or WBS form) will need to refer to (1) the text subject to formal review (2) boilerplate (3) operational information such as chairs/team contact.

Todo: Draft Process Document Language

## Impacted Entities

Todo: Work with a group that plans to seek AC review of a Candidate Rec to advance to Rec.

## Experiment timeline

* TBD, depending on when the Process Document supports experiments, and which group is ready to charter.
* The end date will not be more than 1 year after the start date of the experiment.
