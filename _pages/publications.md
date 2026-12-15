---
layout: academic
title: "Publications"
permalink: /publications/
---

<ul class="publications">
  {% for paper in site.publications reversed %}
    {% unless paper.example %}
      <li>
        <strong>{{ paper.title | escape }}</strong>{% if paper.coauthors %}, with {{ paper.coauthors | escape }}{% endif %}.
        {% if paper.venue %}<cite>{{ paper.venue | escape }}</cite>{% endif %}
        {% assign publication_year = paper.date | date: "%Y" %}
        ({{ paper.year | default: publication_year }}){% if paper.details %}, {{ paper.details | escape }}{% endif %}.
        {% if paper.paperurl %}[<a href="{{ paper.paperurl | escape }}" target="_blank" rel="noopener noreferrer">{% if paper.paperurl contains 'arxiv.org' %}arXiv{% else %}link{% endif %}</a>]{% endif %}
      </li>
    {% endunless %}
  {% endfor %}
</ul>
